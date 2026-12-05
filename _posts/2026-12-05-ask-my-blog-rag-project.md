# Ask My Blog: A Hands-On RAG Project with Spring AI and pgvector

### Introduction

Reading about retrieval-augmented generation (RAG) is useful, but the topics only really click when you build a system and watch it fail. A retriever that looks fine on three demo questions can miss half of the answers on a real question set, and you only find that out by measuring.

This series builds one project from scratch to practice every topic in the RAG stage of the [Learning Path to Become an AI Engineer](https://donny-nguyen.github.io/2026/07/11/learning-path-to-ai-engineer.html): **Ask My Blog**, a question-answering assistant that answers questions from the posts on this blog and cites the posts it used.

The articles are written as a build plan. Each part explains the idea, shows the code to write, and says what to measure before moving on. You can follow along on your own blog, your team's wiki, or any folder of Markdown files.

---

### 1. Why Build It on Your Own Blog

Most RAG tutorials use a sample PDF or a public dataset. A personal knowledge base is a better choice for practice:

- **You know the content.** When the assistant says "Flyway runs migrations in version order," you can tell at a glance if that is right and which post it came from.
- **The data is real and messy.** Posts have code blocks, tables, headings at different levels, and topics that overlap, such as several posts about Spring Boot.
- **It has exact terms.** Annotation names like `@SqsListener`, class names, and CLI flags are the kind of tokens that pure vector search handles badly, which makes hybrid search worth learning.
- **It is small enough to iterate quickly.** A few hundred posts produce a few thousand chunks, so re-indexing takes minutes and an evaluation run takes seconds.
- **The result is useful.** A search box that answers "How do I retry a failed SQS message in Spring Boot?" with a link to the right post is something you can keep.

---

### 2. What the Finished System Does

A user sends a question to `POST /ask`. The service:

1. Optionally rewrites or expands the question.
2. Retrieves candidate chunks with vector search and keyword search, and fuses the two result lists.
3. Reranks the candidates and keeps the best few.
4. Refuses if nothing relevant was found.
5. Sends the chunks to the LLM with instructions to answer only from them and cite them.
6. Returns the answer with links to the posts it used.

```text
                      ┌──────────────── Indexing (offline) ────────────────┐
 _posts/*.md ──► parse ──► chunk ──► embed ──► Postgres + pgvector
                                                 (text, metadata, vector, tsvector)

                      ┌──────────────── Querying (per request) ────────────┐
 question ──► transform ──► vector search ─┐
                         └► keyword search ─┴► fuse (RRF) ──► rerank ──► grounded prompt ──► LLM
                                                                                │
                                              answer + citations ◄─────────────┘
```

Every box in that diagram is one part of the series, and each part adds one box to a working system.

---

### 3. The Stack

| Concern | Choice | Why |
|---|---|---|
| Language and framework | Java 21+, Spring Boot 4, Spring AI 2.x | Matches the rest of this blog, and Spring AI has RAG building blocks (vector stores, advisors, query transformers) |
| Vector and keyword storage | PostgreSQL with the `pgvector` extension | One database for vectors, full-text search, and metadata, so hybrid search is one SQL query away |
| Embedding model | OpenAI `text-embedding-3-small` (compared with a local Ollama model in Part 4) | Cheap, good quality, 1,536 dimensions |
| Chat model | Any chat model Spring AI supports | The retrieval work is model-agnostic |
| Reranker | Cohere Rerank API, or a local cross-encoder | Both are covered in Part 6 |
| Local environment | Docker Compose | Postgres and optional local models start with one command |

Spring AI changes quickly. Before you start, check the [Spring AI reference documentation](https://docs.spring.io/spring-ai/reference/) for the current version and any renamed classes.

---

### 4. Project Structure

The code is organized around one idea: **retrieval is a replaceable component**. Every part of the series adds a new implementation of the same interface, so the evaluation harness and the `/ask` endpoint never change.

```java
public interface Retriever {

    /** Returns the best chunks for the question, best first. */
    List<Document> retrieve(String question, int topK);
}
```

`Document` is Spring AI's `org.springframework.ai.document.Document`, which carries the chunk text, its metadata, and a score.

```text
ask-my-blog/
├── compose.yaml
├── pom.xml
├── eval/
│   ├── questions.json          # Part 3
│   └── results/                # one CSV per evaluation run
└── src/main/java/com/donny/askmyblog/
    ├── ingest/                 # Part 1: PostLoader, chunkers, IngestionService
    ├── retrieval/              # Parts 2, 4-7: Retriever implementations
    │   ├── VectorRetriever.java
    │   ├── KeywordRetriever.java
    │   ├── HybridRetriever.java
    │   ├── RerankingRetriever.java
    │   └── TransformingRetriever.java
    ├── answer/                 # Parts 2 and 8: prompt, citations, refusal
    ├── agent/                  # Part 9: search tools for agentic RAG
    ├── eval/                   # Part 3: evaluation runner and metrics
    └── web/AskController.java
```

The retrievers wrap each other like layers. In the final configuration, the call chain is:

```text
TransformingRetriever → RerankingRetriever → HybridRetriever → (VectorRetriever + KeywordRetriever)
```

---

### 5. The Roadmap

The project takes about four weeks of evenings, plus a stretch goal.

| Part | Week | What you build | RAG topic | What you measure |
|---|---|---|---|---|
| 1 | 1 | Parse posts, chunk by heading and by size, store with metadata and embeddings | Document processing, embeddings | Chunk counts and sizes |
| 2 | 1 | Top-5 vector search and a "use only this context" prompt behind `/ask` | Naive RAG | Manual spot checks |
| 3 | 2 | 30 to 50 questions with the post each answer should come from | Retrieval evaluation | Recall@5 and MRR |
| 4 | 2 | HNSW versus exact search, two embedding models, metadata filters | Vector search | Recall, latency, and filter correctness |
| 5 | 3 | Postgres full-text search fused with vector search | Hybrid search | Recall on exact-term questions |
| 6 | 3 | Retrieve 20, rerank, keep 5 | Reranking | Recall@5 and MRR versus Part 5 |
| 7 | 4 | Query rewriting, multi-query expansion, HyDE, decomposition | Query transformation | Recall per question type, and added latency |
| 8 | 4 | Source links with every answer, refusal when the context is not enough | Citations and grounding | Citation accuracy and refusal rate |
| 9 | Stretch | A search tool the model can call repeatedly, and a small topic graph | Agentic RAG and GraphRAG | Multi-hop questions |

The most important rule of the project is in Part 3: **no change is "better" until the evaluation numbers say so.** Every part after Part 3 ends with a before-and-after table.

---

### 6. What You Should Know First

This series applies the concepts from the earlier RAG articles rather than repeating them:

- [Understanding Embeddings](https://donny-nguyen.github.io/2026/11/09/embeddings.html) explains what embedding vectors are and how similarity is measured.
- [Document Processing for RAG: Parsing and Chunking](https://donny-nguyen.github.io/2026/11/21/document-processing-for-rag.html) covers chunking strategies in depth.
- [Vector Search: Similarity Metrics, ANN Indexes, and Metadata Filtering](https://donny-nguyen.github.io/2026/11/22/vector-search.html) explains HNSW, IVF, and filtering.

You also need Docker, a JDK, and an API key for an embedding and chat model provider. The total API cost of the whole project is a few dollars, because the corpus is small.

---

### 7. How to Use This Series

- **Commit after each part** and tag it (`part-1`, `part-2`, ...). When a later change makes the numbers worse, you can compare against a known state.
- **Keep every evaluation result.** A folder of CSV files, one per run, is the story of the project and the raw material for your own write-up.
- **Change one thing at a time.** If you switch the chunker and the embedding model in the same run, you cannot tell which change moved the score.
- **Write down surprises.** The failures you did not expect are the most valuable thing the project teaches.

---

### Summary

- Ask My Blog is a RAG assistant over the posts on this blog, built with Spring Boot, Spring AI, and Postgres with pgvector.
- A personal blog is a good practice corpus because you know the answers, it has messy real structure, and it contains exact technical terms.
- The design hides retrieval behind one `Retriever` interface, so each part adds a layer without changing the endpoint or the evaluation harness.
- The series follows the RAG stage of the [Learning Path to Become an AI Engineer](https://donny-nguyen.github.io/2026/07/11/learning-path-to-ai-engineer.html): ingestion, naive RAG, evaluation, vector search, hybrid search, reranking, query transformation, citations, and agentic RAG.
- Every improvement is judged by recall@5 and MRR on a fixed question set, not by a few hand-picked demos.

## Series

* [Part 1: Ingesting and Chunking Markdown Posts](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-ingestion.html)
* [Part 2: Building a Naive RAG Endpoint](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-naive-rag.html)
* [Part 3: Building a Retrieval Evaluation Set](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-evaluation-set.html)
* [Part 4: Tuning Vector Search in pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-vector-search-tuning.html)
* [Part 5: Adding Hybrid Search with Reciprocal Rank Fusion](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-hybrid-search.html)
* [Part 6: Reranking Retrieved Chunks](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-reranking.html)
* [Part 7: Query Transformation](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-query-transformation.html)
* [Part 8: Citations, Grounding, and Refusing to Answer](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-citations-and-grounding.html)
* [Part 9: Agentic RAG and a Topic Graph](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-agentic-rag.html)
