# Ask My Blog, Part 4: Tuning Vector Search in pgvector

> This article is part of the [Ask My Blog: A Hands-On RAG Project with Spring AI and pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html) series.

### Introduction

[Vector Search: Similarity Metrics, ANN Indexes, and Metadata Filtering](https://donny-nguyen.github.io/2026/11/22/vector-search.html) explained how HNSW indexes work, why approximate search can miss results, and why filtering is harder than it looks. This part runs those ideas against the Ask My Blog index, with the evaluation harness from [Part 3](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-evaluation-set.html) as the judge.

We run three experiments:

1. **HNSW versus exact search**: How much recall does the approximate index lose, and how much time does it save?
2. **Two embedding models**: Does a different model retrieve better on this blog?
3. **Metadata filters**: Can a question be limited to "only Spring posts" or "only posts from 2026" without breaking search?

---

### 1. Look at the Query Spring AI Runs

Before tuning, know what runs in the database. For cosine distance, Spring AI's pgvector store runs a query of this shape:

```sql
SELECT id, content, metadata, embedding <=> :query_vector AS distance
FROM vector_store
WHERE embedding <=> :query_vector < :max_distance
ORDER BY distance
LIMIT :top_k;
```

`<=>` is pgvector's cosine distance operator (1 minus cosine similarity). With `index-type: HNSW` and `distance-type: COSINE_DISTANCE` in Part 1, Spring AI created an index like this:

```sql
CREATE INDEX ON vector_store USING hnsw (embedding vector_cosine_ops);
```

The operator class in the index must match the operator in the query. An index built with `vector_l2_ops` is ignored by a query that orders by `<=>`, and the query silently falls back to a full scan.

To run the experiments below in SQL, copy a question's embedding from the application log, or select an existing chunk's vector and use it as the query:

```sql
-- use one chunk's embedding as a stand-in query vector
SELECT embedding AS q FROM vector_store
WHERE metadata->>'post_slug' = 'amazon-sqs-in-spring-boot' LIMIT 1 \gset
```

---

### 2. Experiment 1: HNSW Versus Exact Search

#### On the Real Index

Compare the HNSW result with the exact result for the same query vector:

```sql
-- approximate (uses the HNSW index)
EXPLAIN ANALYZE
SELECT id FROM vector_store ORDER BY embedding <=> :'q' LIMIT 20;

-- exact (forces a sequential scan for this transaction only)
BEGIN;
SET LOCAL enable_indexscan = off;
EXPLAIN ANALYZE
SELECT id FROM vector_store ORDER BY embedding <=> :'q' LIMIT 20;
COMMIT;
```

To compare across all evaluation questions, add an `ExactVectorRetriever` that runs the same query with `JdbcTemplate` inside a transaction that sets `enable_indexscan = off`, and run the Part 3 harness on both retrievers.

You will most likely find that, on a few thousand chunks, **the difference is negligible in both directions**. Exact search over a few thousand vectors takes a few milliseconds, and HNSW's recall loss is close to zero at this size. That is a real result worth writing down: an ANN index is a solution to a scale problem, and a personal blog does not have one.

#### At a Scale Where It Matters

To see the trade-off, load a synthetic table with enough vectors to make exact search slow:

```sql
CREATE TABLE scale_test (id bigserial PRIMARY KEY, embedding vector(1536));

-- 200,000 random vectors (takes several minutes)
INSERT INTO scale_test (embedding)
SELECT (SELECT array_agg(random() - 0.5)::vector(1536) FROM generate_series(1, 1536) WHERE g > 0)
FROM generate_series(1, 200000) AS g;

CREATE INDEX ON scale_test USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);
```

The `WHERE g > 0` makes the subquery depend on the outer row, so Postgres generates a new random vector per row instead of reusing one.

Now measure latency and overlap at different values of `hnsw.ef_search`, which controls how many candidates HNSW explores at query time (default 40):

```sql
SET hnsw.ef_search = 40;   -- then 100, then 200
EXPLAIN ANALYZE
SELECT id FROM scale_test ORDER BY embedding <=> (SELECT embedding FROM scale_test WHERE id = 42) LIMIT 10;
```

For each setting, compute recall against the exact result: the fraction of the exact top 10 that the HNSW query also returned. Plot recall against latency. This curve is the core trade-off of every vector database, and producing it once on your own machine makes the theory concrete.

Random vectors are a hard case for HNSW, because they have no cluster structure. Real embeddings usually reach higher recall at the same `ef_search`.

---

### 3. Experiment 2: Comparing Two Embedding Models

The embedding model decides what "similar" means, so it often moves retrieval scores more than any index setting. Compare the OpenAI model from Part 1 with a local open model served by Ollama.

Add Ollama to `compose.yaml`:

```yaml
  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama:/root/.ollama
```

Then pull a model, such as `nomic-embed-text` (768 dimensions), with `docker compose exec ollama ollama pull nomic-embed-text`.

Add the `spring-ai-starter-model-ollama` dependency, and use one Spring profile per embedding model. Each profile writes to its own table, because the vectors have different dimensions and cannot share a column:

```yaml
# application-embed-openai.yaml
spring:
  ai:
    model:
      embedding: openai
    vectorstore:
      pgvector:
        table-name: vector_store_openai
        dimensions: 1536
```

```yaml
# application-embed-ollama.yaml
spring:
  ai:
    model:
      embedding: ollama
    ollama:
      embedding:
        options:
          model: nomic-embed-text
    vectorstore:
      pgvector:
        table-name: vector_store_nomic
        dimensions: 768
```

`spring.ai.model.embedding` selects which provider supplies the `EmbeddingModel` bean when both starters are on the classpath.

Some open models expect task prefixes. `nomic-embed-text` is trained with `search_document: ` before indexed text and `search_query: ` before queries. Leaving them out works, but usually lowers retrieval quality. Read the model card of any model you test.

Ingest once per profile, then run the evaluation once per profile:

| Embedding model | Dimensions | Recall@5 | Recall@20 | MRR | Exact-term recall@5 | Ingest time |
|---|---|---|---|---|---|---|
| `text-embedding-3-small` | 1,536 | | | | | |
| `nomic-embed-text` | 768 | | | | | |

Look beyond the averages. Models often differ most on code-heavy chunks and exact identifiers, which is a good reason to look at the exact-term slice separately.

If you also try a larger model such as `text-embedding-3-large` (3,072 dimensions), note that pgvector's HNSW index supports at most 2,000 dimensions for the `vector` type. Either request fewer dimensions from the API (OpenAI's third-generation models support a `dimensions` parameter), or store the vectors as `halfvec`, which can be indexed up to 4,000 dimensions.

---

### 4. Experiment 3: Metadata Filters

Part 1 stored `category` and `year` with each chunk. Filters let a user, or later an agent, narrow the search: "only Spring posts," "only posts from this year."

Extend the retriever with an optional filter:

```java
public List<Document> retrieve(String question, int topK, String filter) {
    SearchRequest.Builder request = SearchRequest.builder().query(question).topK(topK);
    if (filter != null) {
        request.filterExpression(filter);
    }
    return vectorStore.similaritySearch(request.build());
}
```

```java
retriever.retrieve("How do I add metrics?", 5, "category == 'spring-framework'");
retriever.retrieve("What is new in Java?", 5, "category == 'java' && year >= 2026");
```

Spring AI translates the portable filter syntax into a JSONPath condition on the `metadata` column. Two things to check with real queries:

**Does the filter return enough results?** With an HNSW index, pgvector applies the `WHERE` condition after the index returns candidates. If only 5% of chunks are Spring posts and `ef_search` is 40, the index may return 40 candidates of which only one or two pass the filter, so you get fewer than 5 results. pgvector 0.8 added **iterative index scans**, which keep scanning until enough rows pass the filter:

```sql
SET hnsw.iterative_scan = relaxed_order;
```

Set it per connection, for example with the Hikari `connection-init-sql` property, or run the filtered query yourself with `JdbcTemplate` inside a transaction that sets it.

**Is the filter fast?** Check the plan with `EXPLAIN ANALYZE`. For selective filters on a small table, Postgres may skip the vector index entirely and do an exact search over the filtered rows, which is both correct and fast. That is the planner doing its job.

#### Testing Filter Correctness

Add a few filtered questions to the evaluation set, with an extra `filter` field, and assert two things for each: every returned chunk matches the filter, and the result count equals `topK` whenever enough matching chunks exist. A filter that silently returns 2 results instead of 5 is a recall bug that the average score hides.

---

### 5. Results So Far

Add the rows from this part to the running results table from Part 3:

| Configuration | Recall@5 | Recall@20 | MRR | Exact-term recall@5 | Comparison recall@5 |
|---|---|---|---|---|---|
| Naive, fixed chunks | | | | | |
| Naive, heading chunks | | | | | |
| Exact search (no index) | | | | | |
| Best embedding model | | | | | |

Keep the best embedding model for the rest of the series. If the two models tie, prefer the cheaper or the local one.

---

### Summary

- Know the query your vector store runs. The index operator class must match the distance operator, or Postgres falls back to a full scan without warning.
- On a few thousand chunks, HNSW and exact search give almost the same results and latency. ANN indexes solve a scale problem.
- A synthetic table of a few hundred thousand vectors shows the real trade-off. Measure recall against latency at several `hnsw.ef_search` values.
- Comparing embedding models needs one table per model, because dimensions differ. Use Spring profiles, follow each model's prefix conventions, and compare per question type.
- Metadata filters narrow the search, but with HNSW they can return too few results. Use pgvector's iterative index scans and test that filtered queries return the expected count.

## Series

* [Ask My Blog: A Hands-On RAG Project (overview)](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html)
* [Part 1: Ingesting and Chunking Markdown Posts](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-ingestion.html)
* [Part 2: Building a Naive RAG Endpoint](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-naive-rag.html)
* [Part 3: Building a Retrieval Evaluation Set](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-evaluation-set.html)
* **Part 4: Tuning Vector Search in pgvector** (this article)
* [Part 5: Adding Hybrid Search with Reciprocal Rank Fusion](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-hybrid-search.html)
* [Part 6: Reranking Retrieved Chunks](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-reranking.html)
* [Part 7: Query Transformation](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-query-transformation.html)
* [Part 8: Citations, Grounding, and Refusing to Answer](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-citations-and-grounding.html)
* [Part 9: Agentic RAG and a Topic Graph](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-agentic-rag.html)
