# Ask My Blog, Part 6: Reranking Retrieved Chunks

> This article is part of the [Ask My Blog: A Hands-On RAG Project with Spring AI and pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html) series.

### Introduction

After [Part 5](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-hybrid-search.html), the right post is usually somewhere in the top 20 results, but not always in the top 5 that the model sees. The gap between recall@20 and recall@5 in your results table is the opportunity this part goes after.

A **reranker** looks at the question and each candidate chunk together and scores how well the chunk answers the question. It is too slow to run over the whole index, but fast enough to run over 20 candidates. The pattern is:

1. Retrieve a wide set of candidates cheaply (top 20 from hybrid search).
2. Rerank them with a more accurate model.
3. Keep the top 5 for the prompt.

---

### 1. Why a Reranker Is More Accurate

The embedding model used for retrieval is a **bi-encoder**. It encodes the question and each chunk separately, and similarity is a dot product between two fixed vectors. That is what makes it fast: chunk vectors are computed once at ingestion. But the chunk vector was built without knowing the question, so it has to summarize everything the chunk might be relevant to.

A reranker is usually a **cross-encoder**. It reads the question and the chunk as one input, so every word of the question can attend to every word of the chunk. It can notice that a chunk mentions SQS and retries, but about the producer side, not the consumer the question asks about. That precision costs one model call per (question, chunk) pair at query time, which is why rerankers only see a short candidate list.

| | Bi-encoder (embedding) | Cross-encoder (reranker) |
|---|---|---|
| Input | Question or chunk alone | Question and chunk together |
| Precomputed | Yes, chunk vectors at ingestion | No, scored per query |
| Speed | Searches millions of chunks in milliseconds | Tens to hundreds of chunks per query |
| Accuracy | Good | Better, especially for ranking the top results |

---

### 2. Option A: A Hosted Rerank API

Cohere, Voyage AI, Jina, and others offer rerank endpoints. The request shape is similar across providers: a query, a list of document texts, and how many results to return. This example uses Cohere's v2 rerank endpoint with Spring's `RestClient`:

```java
@Component
public class CohereReranker implements Reranker {

    record RerankRequest(String model, String query, List<String> documents,
                         @JsonProperty("top_n") int topN) {}

    record RerankResponse(List<Result> results) {
        record Result(int index, @JsonProperty("relevance_score") double relevanceScore) {}
    }

    private final RestClient client;
    private final String model;

    public CohereReranker(RestClient.Builder builder,
                          @Value("${askmyblog.rerank.api-key}") String apiKey,
                          @Value("${askmyblog.rerank.model:rerank-v4.0-fast}") String model) {
        this.client = builder.baseUrl("https://api.cohere.com")
                .defaultHeader(HttpHeaders.AUTHORIZATION, "Bearer " + apiKey)
                .build();
        this.model = model;
    }

    @Override
    public List<Document> rerank(String question, List<Document> candidates, int topN) {
        if (candidates.isEmpty()) {
            return candidates;
        }
        List<String> texts = candidates.stream().map(Document::getText).toList();
        RerankResponse response = client.post()
                .uri("/v2/rerank")
                .body(new RerankRequest(model, question, texts, topN))
                .retrieve()
                .body(RerankResponse.class);

        return response.results().stream()
                .map(r -> candidates.get(r.index()).mutate().score(r.relevanceScore()).build())
                .toList();
    }
}
```

The response refers to documents by their index in the request, so the code maps each result back to the original `Document`, keeping its ID and metadata, and replaces the score with the reranker's relevance score. Check the provider's documentation for current model names. Cohere offers faster and more accurate variants of each rerank generation.

---

### 3. Option B: A Local Cross-Encoder

If you prefer not to send blog chunks to another provider, or want to compare an open model, run a cross-encoder such as `BAAI/bge-reranker-v2-m3` locally. Hugging Face's Text Embeddings Inference (TEI) server can serve reranker models with a `/rerank` endpoint:

```yaml
# compose.yaml
  reranker:
    image: ghcr.io/huggingface/text-embeddings-inference:cpu-1.8   # check the TEI README for the current tag
    command: --model-id BAAI/bge-reranker-v2-m3
    ports:
      - "8081:80"
    volumes:
      - tei:/data
```

```java
@Component
public class LocalReranker implements Reranker {

    record TeiRequest(String query, List<String> texts) {}
    record TeiResult(int index, double score) {}

    private final RestClient client;

    public LocalReranker(RestClient.Builder builder) {
        this.client = builder.baseUrl("http://localhost:8081").build();
    }

    @Override
    public List<Document> rerank(String question, List<Document> candidates, int topN) {
        TeiResult[] results = client.post()
                .uri("/rerank")
                .body(new TeiRequest(question, candidates.stream().map(Document::getText).toList()))
                .retrieve()
                .body(TeiResult[].class);

        return Arrays.stream(results)
                .sorted(Comparator.comparingDouble(TeiResult::score).reversed())
                .limit(topN)
                .map(r -> candidates.get(r.index()).mutate().score(r.score()).build())
                .toList();
    }
}
```

On a laptop CPU, reranking 20 chunks of about 500 tokens takes noticeably longer than an API call to a hosted reranker. Measure it. Latency is part of the trade-off, and this is a good point to start recording it alongside recall.

---

### 4. The Reranking Retriever

Both options implement one small interface:

```java
public interface Reranker {
    List<Document> rerank(String question, List<Document> candidates, int topN);
}
```

And a retriever wraps the hybrid retriever:

```java
@Component
@Primary
public class RerankingRetriever implements Retriever {

    private static final int CANDIDATES = 20;

    private final HybridRetriever candidates;
    private final Reranker reranker;

    public RerankingRetriever(HybridRetriever candidates, Reranker reranker) {
        this.candidates = candidates;
        this.reranker = reranker;
    }

    @Override
    public List<Document> retrieve(String question, int topK) {
        return reranker.rerank(question, candidates.retrieve(question, CANDIDATES), topK);
    }
}
```

Move the `@Primary` annotation from `HybridRetriever` to this class. With two `Reranker` beans, pick one with a property and `@ConditionalOnProperty`, or with `@Qualifier`.

#### Plugging into Spring AI's Modular RAG

If you use `RetrievalAugmentationAdvisor` instead of the hand-written pipeline, the same logic fits Spring AI's `DocumentPostProcessor` interface, which runs on the retrieved documents before they are added to the prompt:

```java
public class RerankPostProcessor implements DocumentPostProcessor {

    private final Reranker reranker;

    public RerankPostProcessor(Reranker reranker) {
        this.reranker = reranker;
    }

    @Override
    public List<Document> process(Query query, List<Document> documents) {
        return reranker.rerank(query.text(), documents, 5);
    }
}
```

Register it with `RetrievalAugmentationAdvisor.builder().documentPostProcessors(...)`, and set the retriever's `topK` to 20.

---

### 5. Measuring the Change

Run the harness on `HybridRetriever` and `RerankingRetriever`. The evaluator retrieves 20 results for recall@20, so for the reranking retriever, recall@20 should match hybrid search: reranking only reorders candidates, it cannot find new ones. The changes appear in recall@5 and MRR.

| Configuration | Recall@5 | Recall@20 | MRR | Median latency | Cost per 1,000 questions |
|---|---|---|---|---|---|
| Hybrid | | | | | |
| Hybrid + hosted reranker | | | | | |
| Hybrid + local cross-encoder | | | | | |

Things to look for:

- **Recall@5 should move toward recall@20.** The reranker can only close that gap, so if recall@20 is low, go back to retrieval.
- **MRR usually improves more than recall@5,** because rerankers are best at deciding which candidate is the single most relevant.
- **Try different candidate counts.** Reranking 50 candidates instead of 20 raises the ceiling but costs more. Use recall@50 from hybrid search to decide whether it is worth it.

#### Reranker Scores Are Useful Signals

Unlike cosine similarity, reranker relevance scores are designed to compare a chunk with the question, and they separate relevant from irrelevant candidates much more clearly. Log the top score for every evaluation question, including the out-of-scope ones. You will often see a clear gap between in-scope and out-of-scope questions. Part 8 uses that gap as a threshold to refuse questions the blog cannot answer.

---

### Summary

- Retrieval brings back a wide set of candidates cheaply. A reranker reorders them accurately, and the top few go to the model.
- Embedding models are bi-encoders that score the question and chunk separately. Rerankers are cross-encoders that read them together, which is slower but more precise.
- A hosted rerank API is one HTTP call. A local cross-encoder served by Text Embeddings Inference keeps data local at the cost of latency.
- Wrap the hybrid retriever in a `RerankingRetriever`, or use the same logic as a Spring AI `DocumentPostProcessor`.
- Reranking cannot raise recall@20. It moves recall@5 and MRR toward that ceiling. Record latency and cost next to the scores.
- Reranker scores give a useful relevance signal, which Part 8 uses to decide when to refuse.

## Series

* [Ask My Blog: A Hands-On RAG Project (overview)](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html)
* [Part 1: Ingesting and Chunking Markdown Posts](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-ingestion.html)
* [Part 2: Building a Naive RAG Endpoint](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-naive-rag.html)
* [Part 3: Building a Retrieval Evaluation Set](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-evaluation-set.html)
* [Part 4: Tuning Vector Search in pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-vector-search-tuning.html)
* [Part 5: Adding Hybrid Search with Reciprocal Rank Fusion](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-hybrid-search.html)
* **Part 6: Reranking Retrieved Chunks** (this article)
* [Part 7: Query Transformation](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-query-transformation.html)
* [Part 8: Citations, Grounding, and Refusing to Answer](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-citations-and-grounding.html)
* [Part 9: Agentic RAG and a Topic Graph](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-agentic-rag.html)
