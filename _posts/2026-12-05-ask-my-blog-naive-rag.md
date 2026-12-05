# Ask My Blog, Part 2: Building a Naive RAG Endpoint

> This article is part of the [Ask My Blog: A Hands-On RAG Project with Spring AI and pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html) series.

### Introduction

With the posts chunked and embedded in [Part 1](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-ingestion.html), we can answer questions. This part builds the simplest RAG pipeline that works, usually called **naive RAG**:

1. Embed the question.
2. Take the 5 chunks with the highest cosine similarity.
3. Put them in a prompt that tells the model to answer only from them.
4. Return the answer.

Naive RAG is not a straw man. It often answers most questions correctly, and it is the baseline that every later part has to beat. We build it by hand first, so every step is visible, and then look at the one-line Spring AI version.

---

### 1. The Retriever Interface

All retrieval in the project goes through one interface, introduced in the [series overview](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html):

```java
public interface Retriever {
    List<Document> retrieve(String question, int topK);
}
```

The first implementation is plain vector search:

```java
@Component
public class VectorRetriever implements Retriever {

    private final VectorStore vectorStore;

    public VectorRetriever(VectorStore vectorStore) {
        this.vectorStore = vectorStore;
    }

    @Override
    public List<Document> retrieve(String question, int topK) {
        return vectorStore.similaritySearch(SearchRequest.builder()
                .query(question)
                .topK(topK)
                .build());
    }
}
```

`similaritySearch` embeds the question with the same embedding model used at ingestion, runs a nearest-neighbor query in pgvector, and returns the chunks with their metadata and a similarity score (`document.getScore()`).

Using the same embedding model for chunks and questions is essential. Vectors from different models live in different spaces, and comparing them returns nonsense without any error.

---

### 2. The Grounded Prompt

The prompt has two jobs: give the model the retrieved context, and stop it from answering from its own memory. A model that "knows" Spring Boot will happily answer a question about it even when the retrieved posts say something different, and then the answer cannot be traced back to the blog.

```java
@Service
public class AnswerService {

    private static final String SYSTEM_PROMPT = """
            You answer questions about the blog posts on donny-nguyen.github.io.
            Use only the information in the context below. Do not use prior knowledge.
            If the context does not contain the answer, say:
            "I could not find this in the blog."
            Keep answers short and technical. Include code only if the context has it.
            """;

    private static final String USER_PROMPT = """
            Context:
            {context}

            Question: {question}
            """;

    private final ChatClient chatClient;
    private final Retriever retriever;

    public AnswerService(ChatClient.Builder builder, Retriever retriever) {
        this.chatClient = builder.defaultSystem(SYSTEM_PROMPT).build();
        this.retriever = retriever;
    }

    public AskResponse ask(String question) {
        List<Document> chunks = retriever.retrieve(question, 5);
        String answer = chatClient.prompt()
                .user(u -> u.text(USER_PROMPT)
                        .param("context", formatContext(chunks))
                        .param("question", question))
                .call()
                .content();
        return new AskResponse(answer, chunks.stream().map(Source::from).toList());
    }

    private String formatContext(List<Document> chunks) {
        StringBuilder sb = new StringBuilder();
        for (Document chunk : chunks) {
            sb.append("Post: ").append(chunk.getMetadata().get("title")).append('\n')
              .append(chunk.getText()).append("\n\n---\n\n");
        }
        return sb.toString();
    }
}
```

The parameters are filled in after the template is parsed, so curly braces inside the chunk text (common in Java code) do not break the template.

When more than one `Retriever` bean exists in later parts, mark the one the service should use with `@Primary`, or inject it by name.

---

### 3. The Endpoint

```java
public record AskRequest(String question) {}

public record Source(String title, String url, String heading, Double score) {
    static Source from(Document d) {
        Map<String, Object> m = d.getMetadata();
        return new Source((String) m.get("title"), (String) m.get("url"),
                          (String) m.get("heading"), d.getScore());
    }
}

public record AskResponse(String answer, List<Source> sources) {}
```

```java
@RestController
public class AskController {

    private final AnswerService answers;

    public AskController(AnswerService answers) {
        this.answers = answers;
    }

    @PostMapping("/ask")
    public AskResponse ask(@RequestBody AskRequest request) {
        return answers.ask(request.question());
    }
}
```

Try it:

```bash
curl -s localhost:8080/ask \
  -H 'Content-Type: application/json' \
  -d '{"question": "How do I process SQS messages in Spring Boot?"}' | jq
```

```json
{
  "answer": "Use Spring Cloud AWS and annotate a method with @SqsListener ...",
  "sources": [
    { "title": "Amazon SQS in Spring Boot", "url": "https://donny-nguyen.github.io/2026/12/04/amazon-sqs-in-spring-boot.html", "heading": "3. Receiving Messages", "score": 0.71 }
  ]
}
```

Returning the retrieved sources now, even before Part 8 adds proper citations, makes debugging much easier. When an answer is wrong, the first question is always: did retrieval find the right chunk, or did the model misuse a good one?

---

### 4. The Same Thing with a Spring AI Advisor

Spring AI can do retrieval and prompt augmentation for you with an **advisor**, a component that modifies the request before it reaches the model. `QuestionAnswerAdvisor` (from the `spring-ai-vector-store-advisor` module) does exactly what `AnswerService` does:

```java
String answer = ChatClient.builder(chatModel).build()
        .prompt()
        .advisors(QuestionAnswerAdvisor.builder(vectorStore)
                .searchRequest(SearchRequest.builder().topK(5).build())
                .build())
        .user(question)
        .call()
        .content();
```

`RetrievalAugmentationAdvisor` (from the `spring-ai-rag` module) is the modular version, with plug-in points for query transformers, retrievers, and document post-processors. Part 7 uses its query transformers.

For this project, keep the hand-written version as the main path. The advisor hides the steps we want to measure and swap one at a time. It is still worth knowing, because in a production app with simple needs, the advisor is less code to maintain.

---

### 5. Spot-Check the Baseline

Before building an evaluation set in the next part, ask about ten questions by hand and write down what happens. Use a mix:

| Question type | Example | What often goes wrong |
|---|---|---|
| Direct fact from one post | "What is the default visibility timeout in SQS?" | Usually works |
| Exact term | "What does `@SqsListener` do?" | The embedding of a rare identifier is weak, so the right chunk may rank low |
| Comparison across posts | "Compare Flyway and Liquibase." | Top 5 chunks may all come from one post |
| Vague or conversational | "How do I make my app faster?" | Retrieves generic chunks |
| Not covered by the blog | "How do I configure Kafka Streams?" | The model may answer anyway from its own knowledge |

For each wrong answer, open the `sources` list and classify the failure:

- **Retrieval failure**: The right post is not in the top 5. Parts 4 to 7 address this.
- **Generation failure**: The right chunk is there, but the answer is wrong or ignores it. Prompting and Part 8 address this.
- **Grounding failure**: The model answered a question the blog does not cover. Part 8 addresses this.

In practice, most failures in a RAG system are retrieval failures. That is why the next part builds a way to measure retrieval on its own.

---

### Summary

- Naive RAG embeds the question, retrieves the top 5 chunks by cosine similarity, and asks the model to answer only from them.
- All retrieval goes through a `Retriever` interface, so later parts can replace it without touching the endpoint.
- The system prompt forbids prior knowledge and defines a fixed "not found" answer. Context is passed as a template parameter so code braces do not break the prompt.
- `/ask` returns the retrieved sources with the answer, which turns debugging into a quick check of retrieval versus generation.
- Spring AI's `QuestionAnswerAdvisor` and `RetrievalAugmentationAdvisor` do the same work with less code, but the hand-written version makes each step visible and replaceable.
- Spot-checking a varied set of questions shows where naive RAG breaks: exact terms, comparisons, vague questions, and questions the blog does not cover.

## Series

* [Ask My Blog: A Hands-On RAG Project (overview)](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html)
* [Part 1: Ingesting and Chunking Markdown Posts](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-ingestion.html)
* **Part 2: Building a Naive RAG Endpoint** (this article)
* [Part 3: Building a Retrieval Evaluation Set](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-evaluation-set.html)
* [Part 4: Tuning Vector Search in pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-vector-search-tuning.html)
* [Part 5: Adding Hybrid Search with Reciprocal Rank Fusion](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-hybrid-search.html)
* [Part 6: Reranking Retrieved Chunks](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-reranking.html)
* [Part 7: Query Transformation](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-query-transformation.html)
* [Part 8: Citations, Grounding, and Refusing to Answer](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-citations-and-grounding.html)
* [Part 9: Agentic RAG and a Topic Graph](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-agentic-rag.html)
