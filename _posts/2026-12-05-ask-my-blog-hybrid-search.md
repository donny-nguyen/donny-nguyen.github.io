# Ask My Blog, Part 5: Adding Hybrid Search with Reciprocal Rank Fusion

> This article is part of the [Ask My Blog: A Hands-On RAG Project with Spring AI and pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html) series.

### Introduction

Vector search is good at meaning. Ask "How do I stop a message from being processed twice?" and it finds the post about idempotent consumers, even though the post never uses the word "twice." But it is weak at exact tokens. An identifier like `@SqsListener`, `ef_search`, or `ConcatenationDocumentJoiner` is split into sub-word pieces by the embedding model, and its vector ends up close to many loosely related chunks.

Keyword search has the opposite profile. It finds the exact token every time, and misses paraphrases completely.

**Hybrid search** runs both and merges the results. This part adds Postgres full-text search to the same `vector_store` table, merges the two ranked lists with **reciprocal rank fusion (RRF)**, and checks the result on the exact-term questions from [Part 3](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-evaluation-set.html).

---

### 1. Full-Text Search in Postgres

Postgres has built-in full-text search. A `tsvector` is a document turned into normalized terms (lowercased, stemmed, stop words removed), and a `tsquery` is a search condition over those terms. A GIN index makes matching fast.

Add a generated `tsvector` column to the table Spring AI created, with the post title weighted higher than the body:

```sql
ALTER TABLE vector_store
    ADD COLUMN IF NOT EXISTS content_tsv tsvector
    GENERATED ALWAYS AS (
        setweight(to_tsvector('english', coalesce(metadata->>'title', '')), 'A') ||
        setweight(to_tsvector('english', content), 'B')
    ) STORED;

CREATE INDEX IF NOT EXISTS vector_store_content_tsv_idx
    ON vector_store USING gin (content_tsv);
```

Because the column is generated, Postgres fills it on every insert and update. The ingestion code from [Part 1](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-ingestion.html) does not change. Put the statements in `src/main/resources/schema.sql` with `spring.sql.init.mode=always`, or in a Flyway migration, so they run on every fresh database. They must run after Spring AI has created the table.

See how a technical term is tokenized before trusting it:

```sql
SELECT to_tsvector('english', 'Use @SqsListener with maxConcurrentMessages');
-- something like: 'maxconcurrentmessag':4 'sqslisten':2 'use':1
```

The `@` is dropped and the term is stemmed, but the identifier survives as one searchable token, which is what we need.

#### The AND Problem

The obvious query function, `websearch_to_tsquery`, joins every word with AND. That suits a search box where users type keywords, but RAG questions are full sentences: "What does @SqsListener do when the handler throws an exception?" requires every one of those terms to appear in the same chunk, so it usually matches nothing.

Turn the query into an OR of its terms and let the ranking function reward chunks that match more of them:

```sql
to_tsquery('english', replace(plainto_tsquery('english', :question)::text, ' & ', ' | '))
```

`plainto_tsquery` normalizes the question and drops stop words, and the `replace` turns `'sqslisten' & 'handler' & 'throw' & 'except'` into the OR form.

---

### 2. The Keyword Retriever

```java
@Component
public class KeywordRetriever implements Retriever {

    private static final String SQL = """
            SELECT id, content, metadata::text AS metadata,
                   ts_rank_cd(content_tsv, query) AS rank
            FROM vector_store,
                 to_tsquery('english', replace(plainto_tsquery('english', ?)::text, ' & ', ' | ')) AS query
            WHERE content_tsv @@ query
            ORDER BY rank DESC
            LIMIT ?
            """;

    private final JdbcTemplate jdbc;
    private final JsonMapper json;

    public KeywordRetriever(JdbcTemplate jdbc, JsonMapper json) {
        this.jdbc = jdbc;
        this.json = json;
    }

    @Override
    public List<Document> retrieve(String question, int topK) {
        return jdbc.query(SQL, (rs, i) -> Document.builder()
                .id(rs.getString("id"))
                .text(rs.getString("content"))
                .metadata(parse(rs.getString("metadata")))
                .score(rs.getDouble("rank"))
                .build(), question, topK);
    }

    private Map<String, Object> parse(String metadataJson) {
        return json.readValue(metadataJson, new TypeReference<Map<String, Object>>() {});
    }
}
```

Run the Part 3 harness on `KeywordRetriever` alone. Expect it to beat vector search on the exact-term slice and lose clearly on the paraphrase slice. That contrast is the reason hybrid search exists.

#### Is This BM25?

Not quite. `ts_rank_cd` scores term frequency and proximity, but it does not use the inverse document frequency (IDF) and length normalization that make BM25 the standard for keyword relevance. For a blog-sized corpus, it works well enough to learn hybrid search. If you want real BM25 inside Postgres, look at extensions such as ParadeDB's `pg_search` or VectorChord-BM25. In larger systems, the keyword side is often Elasticsearch or OpenSearch.

---

### 3. Merging the Lists with Reciprocal Rank Fusion

The two retrievers return scores on unrelated scales. Cosine similarity sits between 0 and 1, while `ts_rank_cd` values are small numbers that depend on chunk length. Adding them, or even normalizing them, is fragile.

**Reciprocal rank fusion** ignores the scores and uses only ranks. Each chunk gets a fused score summed over every list it appears in:

```text
RRF(chunk) = Σ  1 / (k + rank_in_list)
```

`k` is a constant, usually 60, that keeps a single first-place result from dominating. A chunk ranked 1st in one list and absent from the other scores 1/61 ≈ 0.0164. A chunk ranked 3rd in both lists scores 2/63 ≈ 0.0317. Agreement between the two retrievers is rewarded, which is exactly the behavior we want.

```java
public final class ReciprocalRankFusion {

    private ReciprocalRankFusion() {}

    public static List<Document> fuse(List<List<Document>> rankedLists, int k, int topK) {
        Map<String, Double> scores = new HashMap<>();
        Map<String, Document> byId = new HashMap<>();

        for (List<Document> list : rankedLists) {
            for (int rank = 0; rank < list.size(); rank++) {
                Document doc = list.get(rank);
                scores.merge(doc.getId(), 1.0 / (k + rank + 1), Double::sum);
                byId.putIfAbsent(doc.getId(), doc);
            }
        }

        return scores.entrySet().stream()
                .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
                .limit(topK)
                .map(e -> byId.get(e.getKey()).mutate().score(e.getValue()).build())
                .toList();
    }
}
```

Fusion works because both retrievers read the same table, so a chunk has the same ID in both lists. The fused score replaces the original score, so downstream code always sees one consistent ranking. RRF is written generically over any number of lists, and Part 7 reuses it to merge results from several rewritten queries.

---

### 4. The Hybrid Retriever

```java
@Component
@Primary
public class HybridRetriever implements Retriever {

    private static final int CANDIDATES_PER_RETRIEVER = 20;
    private static final int RRF_K = 60;

    private final VectorRetriever vector;
    private final KeywordRetriever keyword;

    public HybridRetriever(VectorRetriever vector, KeywordRetriever keyword) {
        this.vector = vector;
        this.keyword = keyword;
    }

    @Override
    public List<Document> retrieve(String question, int topK) {
        CompletableFuture<List<Document>> v =
                CompletableFuture.supplyAsync(() -> vector.retrieve(question, CANDIDATES_PER_RETRIEVER));
        CompletableFuture<List<Document>> kw =
                CompletableFuture.supplyAsync(() -> keyword.retrieve(question, CANDIDATES_PER_RETRIEVER));
        return ReciprocalRankFusion.fuse(List.of(v.join(), kw.join()), RRF_K, topK);
    }
}
```

The two searches run in parallel, so hybrid search costs about as much latency as the slower of the two, not their sum. Each side contributes 20 candidates, which gives fusion enough overlap to work with.

Two settings are worth an experiment:

- **Candidates per retriever.** Try 10, 20, and 50. Too few and good chunks never get a chance to be fused. Too many adds noise from the tail of each list.
- **Weighting.** If one retriever is clearly stronger on your data, multiply its RRF contribution by a weight such as 1.5. Change this only if the evaluation shows a gain.

---

### 5. Measuring the Change

Run the harness on `VectorRetriever`, `KeywordRetriever`, and `HybridRetriever`, and look at the slices, not just the average:

| Retriever | Recall@5 | Recall@20 | MRR | Exact-term recall@5 | Paraphrase recall@5 |
|---|---|---|---|---|---|
| Vector only | | | | | |
| Keyword only | | | | | |
| Hybrid (RRF) | | | | | |

The typical pattern is that keyword search wins on exact terms, vector search wins on paraphrases, and hybrid search is close to the best of both on each slice. If hybrid search is worse than vector search on paraphrase questions, the keyword side is adding noise to the top ranks. Reduce its candidate count or weight.

Also test the questions that motivated this part directly:

```bash
curl -s localhost:8080/ask -H 'Content-Type: application/json' \
  -d '{"question": "What does @SqsListener do?"}' | jq '.sources[].title'
```

---

### Summary

- Vector search handles meaning and paraphrase, keyword search handles exact tokens such as annotations and class names. Hybrid search runs both.
- Postgres full-text search can live in the same table as the vectors: a generated, weighted `tsvector` column with a GIN index, and no change to ingestion.
- Natural-language questions need an OR query, not the default AND, or keyword search matches almost nothing.
- `ts_rank_cd` is not true BM25. It is good enough for a small corpus, and extensions like `pg_search` provide real BM25 in Postgres.
- Reciprocal rank fusion merges lists by rank, not score, so it needs no score normalization and rewards chunks both retrievers agree on.
- Run both searches in parallel, tune the candidate count, and check the exact-term and paraphrase slices separately.

## Series

* [Ask My Blog: A Hands-On RAG Project (overview)](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html)
* [Part 1: Ingesting and Chunking Markdown Posts](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-ingestion.html)
* [Part 2: Building a Naive RAG Endpoint](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-naive-rag.html)
* [Part 3: Building a Retrieval Evaluation Set](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-evaluation-set.html)
* [Part 4: Tuning Vector Search in pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-vector-search-tuning.html)
* **Part 5: Adding Hybrid Search with Reciprocal Rank Fusion** (this article)
* [Part 6: Reranking Retrieved Chunks](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-reranking.html)
* [Part 7: Query Transformation](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-query-transformation.html)
* [Part 8: Citations, Grounding, and Refusing to Answer](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-citations-and-grounding.html)
* [Part 9: Agentic RAG and a Topic Graph](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-agentic-rag.html)
