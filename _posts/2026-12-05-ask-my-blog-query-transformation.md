# Ask My Blog, Part 7: Query Transformation (Rewriting, Multi-Query, HyDE, and Decomposition)

> This article is part of the [Ask My Blog: A Hands-On RAG Project with Spring AI and pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html) series.

### Introduction

So far every part has improved how we search. This part improves **what** we search for. Users do not write queries the way posts are written. They ask vague questions ("How do I make my app handle more load?"), follow-ups ("And how do I test that?"), and compound questions ("Compare Flyway and Liquibase"). Each of these retrieves poorly when embedded as is.

**Query transformation** uses an LLM to turn the user's question into one or more better search queries before retrieval. This part builds four techniques and measures each on the question types they target:

| Technique | What it does | Targets |
|---|---|---|
| Rewriting | Turns a conversational question into a clear search query | Vague and wordy questions, follow-ups |
| Multi-query expansion | Generates several phrasings and merges their results | Paraphrase questions |
| HyDE | Embeds a hypothetical answer instead of the question | Questions phrased very differently from the post |
| Decomposition | Splits a compound question into sub-questions | Comparison questions |

Every technique adds at least one LLM call before retrieval, so every technique also adds latency. The evaluation from [Part 3](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-evaluation-set.html) decides which ones earn it.

---

### 1. A Chat Client for Transformations

Transformations should be deterministic and cheap. Use a small, fast model with temperature 0, separate from the settings used to write answers.

Spring AI's auto-configured `ChatClient.Builder` is a prototype bean, so every component that injects it gets its own copy. Each transformation component configures its copy in the constructor with a small helper:

```java
final class TransformationClients {

    private TransformationClients() {}

    static ChatClient.Builder lowTemperature(ChatClient.Builder builder) {
        return builder.defaultOptions(ChatOptions.builder().temperature(0.0).build());
    }
}
```

In the snippets below, `transformationChatClientBuilder` is a builder prepared this way, for example `TransformationClients.lowTemperature(builder)` in the constructor of the component that uses it.

Set the transformation model name in the same options if your provider offers a cheaper model than the one used for answers.

---

### 2. Query Rewriting

Spring AI's `RewriteQueryTransformer` asks the model to rewrite a query so it works better for search: remove filler, keep the key terms, and make the intent explicit.

```java
QueryTransformer rewriter = RewriteQueryTransformer.builder()
        .chatClientBuilder(transformationChatClientBuilder)
        .build();

Query rewritten = rewriter.transform(new Query(
        "I keep getting the same SQS message again and again in my Spring app, what am I doing wrong?"));
// e.g. "SQS message redelivered repeatedly Spring Boot visibility timeout acknowledgement"
```

#### Follow-up Questions

A follow-up like "And how do I test that?" cannot be searched at all without the conversation. `CompressionQueryTransformer` combines the history and the follow-up into one standalone query:

```java
Query followUp = Query.builder()
        .text("And how do I test that?")
        .history(new UserMessage("How do I process SQS messages in Spring Boot?"),
                 new AssistantMessage("Use Spring Cloud AWS and an @SqsListener method ..."))
        .build();

QueryTransformer compressor = CompressionQueryTransformer.builder()
        .chatClientBuilder(transformationChatClientBuilder)
        .build();

Query standalone = compressor.transform(followUp);
// e.g. "How to test an @SqsListener SQS consumer in Spring Boot"
```

To support this in `/ask`, add an optional `history` list to `AskRequest`, and compress only when the history is not empty. The two `follow-up` questions in the evaluation set need their history stored with them.

---

### 3. Multi-Query Expansion

One phrasing of a question finds the chunks that are close to that phrasing. Several phrasings cover more of the ways a post might express the same idea. `MultiQueryExpander` generates them:

```java
MultiQueryExpander expander = MultiQueryExpander.builder()
        .chatClientBuilder(transformationChatClientBuilder)
        .numberOfQueries(3)
        .includeOriginal(true)
        .build();

List<Query> queries = expander.expand(new Query("How do I keep secrets out of my container images?"));
```

Run hybrid search for each query in parallel, then merge the result lists with the `ReciprocalRankFusion` class from [Part 5](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-hybrid-search.html). A chunk that several phrasings retrieve rises to the top.

Spring AI also has a `ConcatenationDocumentJoiner` that merges results by concatenation and removes duplicates. RRF is a better fit here because it keeps the ranking information.

---

### 4. HyDE: Hypothetical Document Embeddings

A question and its answer often look different. The question "Why does my pod keep restarting?" shares few words with a post section that explains liveness probes, `CrashLoopBackOff`, and memory limits. HyDE bridges that gap by asking the model to write a short, plausible answer first, then embedding the *answer*, which looks much more like the post.

```java
@Component
public class HydeGenerator {

    private static final String PROMPT = """
            Write a short paragraph, in the style of a technical blog post, that answers the question.
            It does not need to be correct. It will only be used to search for similar text.

            Question: {question}
            """;

    private final ChatClient chatClient;

    public HydeGenerator(ChatClient.Builder builder) {
        this.chatClient = TransformationClients.lowTemperature(builder).build();
    }

    public String hypotheticalAnswer(String question) {
        return chatClient.prompt()
                .user(u -> u.text(PROMPT).param("question", question))
                .call()
                .content();
    }
}
```

The hypothetical answer may contain made-up details. That is acceptable, because it is only used to search and never shown to the user. Two rules keep HyDE safe:

- **Use the hypothetical answer for the vector search only.** Keyword search should still use the original question. Otherwise, invented terms in the hypothetical answer match unrelated chunks exactly.
- **Rerank against the original question.** The reranker must judge chunks against what the user asked, not against the model's guess.

```java
List<Document> vectorHits = vector.retrieve(hyde.hypotheticalAnswer(question), 20);
List<Document> keywordHits = keyword.retrieve(question, 20);
List<Document> fused = ReciprocalRankFusion.fuse(List.of(vectorHits, keywordHits), 60, 20);
List<Document> top = reranker.rerank(question, fused, 5);
```

HyDE tends to help when the model already knows the domain well enough to write a plausible answer, as with the mainstream technologies on this blog. It helps less, or hurts, for project-specific facts the model cannot guess.

---

### 5. Decomposition for Compound Questions

"Compare Flyway and Liquibase" needs content about both tools. A single search tends to return the five chunks most similar to the whole question, which may all describe one of them. Decomposition splits the question first, using structured output so the result is easy to process:

```java
record SubQuestions(List<String> questions) {}

@Component
public class QuestionDecomposer {

    private static final String PROMPT = """
            Split the question into the smallest set of independent search questions
            needed to answer it. If the question is already simple, return it unchanged
            as the only item. Return at most 4 questions.

            Question: {question}
            """;

    private final ChatClient chatClient;

    public QuestionDecomposer(ChatClient.Builder builder) {
        this.chatClient = TransformationClients.lowTemperature(builder).build();
    }

    public List<String> decompose(String question) {
        SubQuestions result = chatClient.prompt()
                .user(u -> u.text(PROMPT).param("question", question))
                .call()
                .entity(SubQuestions.class);
        return result.questions().isEmpty() ? List.of(question) : result.questions();
    }
}
```

Retrieve and rerank for each sub-question, then **interleave** the results, taking the best chunk from each sub-question in turn. Interleaving guarantees every part of the question is represented in the final top 5. Plain RRF would not, because the sub-questions retrieve mostly different chunks.

```java
public List<Document> retrieveDecomposed(List<String> subQuestions, int topK) {
    List<List<Document>> perSubQuestion = subQuestions.parallelStream()
            .map(sub -> rerankingRetriever.retrieve(sub, topK))
            .toList();

    LinkedHashMap<String, Document> merged = new LinkedHashMap<>();
    for (int rank = 0; merged.size() < topK; rank++) {
        boolean added = false;
        for (List<Document> list : perSubQuestion) {
            if (rank < list.size()) {
                merged.putIfAbsent(list.get(rank).getId(), list.get(rank));
                added = true;
            }
        }
        if (!added) {
            break;
        }
    }
    return merged.values().stream().limit(topK).toList();
}
```

---

### 6. Putting It Together

Applying every technique to every question is slow and expensive: rewriting, expansion, HyDE, and decomposition together add four LLM calls before retrieval even starts. A practical `TransformingRetriever` applies them selectively:

```java
@Component
@Primary
public class TransformingRetriever implements Retriever {

    // fields and constructor omitted

    @Override
    public List<Document> retrieve(String question, int topK) {
        List<String> subQuestions = decomposer.decompose(question);
        if (subQuestions.size() > 1) {
            return retrieveDecomposed(subQuestions, topK);
        }
        List<Query> queries = expander.expand(rewriter.transform(new Query(question)));
        List<List<Document>> results = queries.parallelStream()
                .map(q -> hybrid.retrieve(q.text(), 20))
                .toList();
        List<Document> fused = ReciprocalRankFusion.fuse(results, 60, 20);
        return reranker.rerank(question, fused, topK);   // always rerank against the original question
    }
}
```

Make each technique switchable with a property, such as `askmyblog.transform.rewrite=true`, so you can evaluate each one alone and in combination.

---

### 7. Measuring the Change

Evaluate each technique separately against the Part 6 configuration, and read the slices. A technique that helps one question type often hurts another.

| Configuration | Recall@5 | MRR | Paraphrase recall@5 | Comparison recall@5 | Follow-up recall@5 | Added latency |
|---|---|---|---|---|---|---|
| Part 6 (hybrid + rerank) | | | | | | 0 |
| + rewriting | | | | | | |
| + multi-query (3) | | | | | | |
| + HyDE | | | | | | |
| + decomposition | | | | | | |
| Best combination | | | | | | |

Common outcomes worth checking for:

- **Rewriting can remove the exact terms that hybrid search relies on.** Check the exact-term slice, and instruct the rewriter to keep identifiers unchanged if it drops them.
- **Multi-query expansion helps recall@20 more than recall@5.** The reranker turns that into a recall@5 gain.
- **Decomposition should leave simple questions alone.** Log how often it splits a question that did not need splitting.
- **Latency adds up.** If a technique helps one small slice, consider applying it only when a cheap check (such as the word "compare" or "versus") suggests that slice.

---

### Summary

- Query transformation improves what you search for, using an LLM before retrieval. Use a small model at temperature 0.
- Rewriting cleans up vague questions. `CompressionQueryTransformer` turns follow-ups into standalone questions using the conversation history.
- Multi-query expansion searches several phrasings and merges them with RRF.
- HyDE embeds a hypothetical answer, which looks more like the post than the question does. Use it for vector search only, and rerank against the original question.
- Decomposition splits compound questions. Retrieve per sub-question and interleave, so every part of the question is covered.
- Each technique adds latency and helps specific question types. Evaluate them one at a time, by slice, and apply them selectively.

## Series

* [Ask My Blog: A Hands-On RAG Project (overview)](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html)
* [Part 1: Ingesting and Chunking Markdown Posts](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-ingestion.html)
* [Part 2: Building a Naive RAG Endpoint](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-naive-rag.html)
* [Part 3: Building a Retrieval Evaluation Set](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-evaluation-set.html)
* [Part 4: Tuning Vector Search in pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-vector-search-tuning.html)
* [Part 5: Adding Hybrid Search with Reciprocal Rank Fusion](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-hybrid-search.html)
* [Part 6: Reranking Retrieved Chunks](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-reranking.html)
* **Part 7: Query Transformation** (this article)
* [Part 8: Citations, Grounding, and Refusing to Answer](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-citations-and-grounding.html)
* [Part 9: Agentic RAG and a Topic Graph](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-agentic-rag.html)
