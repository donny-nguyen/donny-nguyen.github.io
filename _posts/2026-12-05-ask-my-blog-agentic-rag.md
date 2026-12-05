# Ask My Blog, Part 9: Agentic RAG and a Topic Graph

> This article is part of the [Ask My Blog: A Hands-On RAG Project with Spring AI and pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html) series.

### Introduction

Every pipeline in this series so far has a fixed shape: transform the question, retrieve once, rerank, answer. The code decides when and how to search, and the model only writes the final answer.

Some questions do not fit that shape:

- "What does the blog say about health checks in both Docker and Kubernetes?" needs two searches with different filters.
- "Which post should I read before the Amazon SQS in Spring Boot post?" needs to find one post, then look at what it builds on.
- "Hi, what can you help me with?" needs no search at all.

In **agentic RAG**, the model decides. It gets search as a tool, and it can call the tool zero, one, or several times, with queries and filters of its choosing, before answering. This stretch part builds that, and then adds a small **topic graph** so the model can follow connections between posts, a first step toward GraphRAG.

---

### 1. Search as a Tool

Spring AI exposes Java methods to the model as tools with the `@Tool` annotation. The model sees each tool's name, description, and parameters, and can ask for a call. Spring AI runs the method and sends the result back to the model, looping until the model writes a final answer.

The tools class wraps the retriever from [Part 7](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-query-transformation.html), or the one from [Part 6](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-reranking.html) if query transformation did not earn its latency. Create one instance per request, because it collects the sources the model saw:

```java
public class BlogSearchTools {

    private static final int MAX_SEARCHES = 4;

    private final Retriever retriever;
    private final CategoryCounts categories;
    private final List<Document> sources = new ArrayList<>();
    private int searches = 0;

    public BlogSearchTools(Retriever retriever, CategoryCounts categories) {
        this.retriever = retriever;
        this.categories = categories;
    }

    @Tool(description = """
            Search the blog for passages relevant to a query. Returns numbered passages.
            Cite passages in the answer by their number, like [3].
            Use a specific query. Search again with a different query if the results are not relevant.
            """)
    public String searchBlog(
            @ToolParam(description = "A focused search query") String query,
            @ToolParam(description = "Optional category to limit the search, from listCategories",
                       required = false) String category) {
        if (++searches > MAX_SEARCHES) {
            return "Search limit reached. Answer with the passages you already have, or say the blog does not cover it.";
        }
        List<Document> hits = retriever.retrieve(query, 5).stream()
                .filter(d -> category == null || category.equals(d.getMetadata().get("category")))
                .toList();
        if (hits.isEmpty()) {
            return "No relevant passages found.";
        }
        StringBuilder sb = new StringBuilder();
        for (Document hit : hits) {
            sources.add(hit);
            sb.append("[").append(sources.size()).append("] ")
              .append(hit.getMetadata().get("title")).append(" > ").append(hit.getMetadata().get("heading"))
              .append(" (post_slug: ").append(hit.getMetadata().get("post_slug")).append(")")
              .append('\n').append(hit.getText()).append("\n\n");
        }
        return sb.toString();
    }

    @Tool(description = "List the blog's categories with the number of posts in each.")
    public Map<String, Integer> listCategories() {
        return categories.counts();
    }

    public List<Document> sources() {
        return sources;
    }
}
```

Three decisions in this class matter more than they look:

- **Source numbers are global across calls.** The second search continues numbering where the first stopped, so the citation code from [Part 8](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-citations-and-grounding.html) works unchanged on `sources()`.
- **The search budget is enforced in code.** The prompt can ask the model to be efficient, but only the counter guarantees that a confused model cannot loop through dozens of searches.
- **The category filter here is applied after retrieval** to keep the example short, which can leave fewer than 5 results. In the real code, pass it down as a metadata filter, as in [Part 4](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-vector-search-tuning.html).

---

### 2. The Agent Loop

```java
@Service
public class AgentAnswerService {

    private static final String SYSTEM_PROMPT = """
            You answer questions about the blog posts on donny-nguyen.github.io.
            Use the searchBlog tool to find information. You may search several times,
            for example once per part of a compound question.
            Answer only from passages returned by the tools, and cite them by number, like [2].
            If the passages do not answer the question, say "I could not find this in the blog."
            If the message is not a question about the blog's content, answer without searching.
            """;

    private final ChatClient chatClient;
    private final Retriever retriever;
    private final CategoryCounts categories;
    private final CitationService citations;

    // constructor omitted

    public AskResponse ask(String question) {
        BlogSearchTools tools = new BlogSearchTools(retriever, categories);
        String answer = chatClient.prompt()
                .system(SYSTEM_PROMPT)
                .user(question)
                .tools(tools)
                .call()
                .content();
        return citations.build(answer, tools.sources());
    }
}
```

`CitationService` is the citation and refusal logic from Part 8, moved into its own class so both the pipeline and the agent use it. The pre-generation score threshold from Part 8 no longer applies, because retrieval now happens inside the loop. The "no valid citations means refusal" layer still does.

Log every tool call with its arguments. Reading what the model searched for is the fastest way to understand and improve agent behavior, and it often shows queries that are better than the user's original question.

---

### 3. Pipeline Versus Agent

Add 5 to 10 **multi-hop** questions to the evaluation set: questions that need two or more searches, or a search that depends on a previous result. Then compare the Part 8 pipeline with the agent on the whole set:

| Configuration | Recall@5 (posts cited) | Multi-hop correct | Refusal rate (out-of-scope) | Median latency | LLM calls per question |
|---|---|---|---|---|---|
| Part 8 pipeline | | | | | |
| Agent | | | | | |

For the agent, measure recall on the posts in `sources()`, because the agent does not return a single ranked list.

The usual outcome is that the agent wins on multi-hop and comparison questions, ties or loses slightly on simple fact questions, and is slower and more expensive on everything. That suggests a hybrid design many production systems use: run the fast pipeline by default, and route to the agent only for questions the pipeline handles poorly, such as when decomposition from Part 7 returns more than one sub-question.

---

### 4. Stretch: A Small Topic Graph

Vector search finds chunks that are *similar* to the question. It cannot answer questions about *relationships*: which posts build on which, or what connects two topics. **GraphRAG** adds a graph of entities and relationships that retrieval can follow.

Full GraphRAG systems extract entities from every chunk and summarize communities of related entities. For a blog, a much smaller graph already helps, and Postgres is enough to store it.

```sql
CREATE TABLE post (
    slug     text PRIMARY KEY,
    title    text NOT NULL,
    url      text NOT NULL,
    category text NOT NULL
);

CREATE TABLE post_link (
    from_slug text REFERENCES post,
    to_slug   text REFERENCES post,
    PRIMARY KEY (from_slug, to_slug)
);

CREATE TABLE post_topic (
    slug  text REFERENCES post,
    topic text NOT NULL,
    PRIMARY KEY (slug, topic)
);
```

#### Edges That Already Exist: Links Between Posts

The posts already link to each other: series parts link to their overview, and newer posts link to the posts they build on. Extract those links during ingestion with the same URL pattern used by `CategoryIndex` in [Part 1](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-ingestion.html). A link from post A to post B usually means "B is background for A," which is exactly the "what should I read first" relationship.

#### Edges from the LLM: Topics

Ask a model to tag each post with a few topics, using structured output. Give it the topics found so far, so it reuses "spring-boot" instead of inventing "Spring Boot 3" and "SpringBoot":

```java
record PostTopics(List<String> topics) {}

PostTopics tags = chatClient.prompt()
        .user(u -> u.text("""
                List 3 to 6 topics this blog post covers, as lowercase hyphenated names.
                Reuse topics from this list when they fit: {known}

                Post:
                {post}
                """)
                .param("known", String.join(", ", knownTopics))
                .param("post", post.markdown()))
        .call()
        .entity(PostTopics.class);
```

Review the topic list by hand once and merge near-duplicates. A small, clean vocabulary is worth more than a large, noisy one.

#### A Graph Tool for the Agent

Expose the graph as one more tool:

```java
@Tool(description = """
        Find posts related to a given post: posts it links to, posts that link to it,
        and posts that share topics with it. Use the post_slug from a search result.
        """)
public List<RelatedPost> relatedPosts(@ToolParam(description = "The post slug") String slug) {
    return jdbc.query("""
            SELECT p.slug, p.title, p.url,
                   EXISTS (SELECT 1 FROM post_link l WHERE l.from_slug = ? AND l.to_slug = p.slug) AS linked_from,
                   EXISTS (SELECT 1 FROM post_link l WHERE l.from_slug = p.slug AND l.to_slug = ?) AS links_to,
                   (SELECT count(*) FROM post_topic a JOIN post_topic b ON a.topic = b.topic
                    WHERE a.slug = ? AND b.slug = p.slug) AS shared_topics
            FROM post p
            WHERE p.slug <> ?
            ORDER BY linked_from DESC, links_to DESC, shared_topics DESC
            LIMIT 8
            """,
            (rs, i) -> new RelatedPost(rs.getString("slug"), rs.getString("title"), rs.getString("url"),
                    rs.getBoolean("linked_from"), rs.getBoolean("links_to"), rs.getInt("shared_topics")),
            slug, slug, slug, slug);
}
```

The search results from Section 1 include each passage's `post_slug`, so the model has slugs to pass in. Now "Which post should I read before Amazon SQS in Spring Boot?" becomes: search for the post, call `relatedPosts` with its slug, and recommend the posts it links to. That answer is impossible with similarity search alone.

---

### 5. Where to Go Next

This is the last part of the series, and the project now covers every topic in the RAG stage of the [Learning Path to Become an AI Engineer](https://donny-nguyen.github.io/2026/07/11/learning-path-to-ai-engineer.html). Natural next steps follow the later stages of the learning path:

- **Stage 5, evaluation**: Turn the evaluation runner into a CI job that fails when recall or faithfulness drops, and add more LLM-judged metrics.
- **Stage 6, agents**: Give the agent more tools, such as reading a whole post, and study planning and memory.
- **Stage 7, production**: Add tracing for every retrieval and tool call, token and cost tracking, caching of embeddings and answers, and re-ingestion when a post changes.

---

### Summary

- Agentic RAG gives the model search as a tool, so it can search zero, one, or several times with its own queries and filters.
- Implement tools with Spring AI's `@Tool`, one instance per request. Number sources globally across calls so citation code still works, and enforce a search budget in code.
- Log every tool call. The model's own queries show how it reasons and where retrieval falls short.
- The agent usually wins on multi-hop and comparison questions and costs more latency and tokens. Route to it selectively.
- A small topic graph in Postgres, built from existing links between posts and LLM-extracted topics, lets the agent answer relationship questions that similarity search cannot.

## Series

* [Ask My Blog: A Hands-On RAG Project (overview)](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html)
* [Part 1: Ingesting and Chunking Markdown Posts](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-ingestion.html)
* [Part 2: Building a Naive RAG Endpoint](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-naive-rag.html)
* [Part 3: Building a Retrieval Evaluation Set](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-evaluation-set.html)
* [Part 4: Tuning Vector Search in pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-vector-search-tuning.html)
* [Part 5: Adding Hybrid Search with Reciprocal Rank Fusion](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-hybrid-search.html)
* [Part 6: Reranking Retrieved Chunks](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-reranking.html)
* [Part 7: Query Transformation](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-query-transformation.html)
* [Part 8: Citations, Grounding, and Refusing to Answer](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-citations-and-grounding.html)
* **Part 9: Agentic RAG and a Topic Graph** (this article)
