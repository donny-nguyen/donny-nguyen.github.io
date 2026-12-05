# Ask My Blog, Part 8: Citations, Grounding, and Refusing to Answer

> This article is part of the [Ask My Blog: A Hands-On RAG Project with Spring AI and pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html) series.

### Introduction

Parts 4 to 7 improved retrieval. This part turns to the answer itself, and to the two properties that make a RAG system trustworthy:

- **Citations**: Every claim in the answer points to the post section it came from, with a link the reader can click to check it.
- **Grounding and refusal**: The assistant answers only from the retrieved content, and says "I could not find this in the blog" when the content is not there, instead of falling back on the model's general knowledge.

A wrong answer with no source is a guess. A wrong answer with a source is a bug you can find. And a refusal on a question the blog does not cover is the correct answer, not a failure.

---

### 1. Number the Sources in the Prompt

The model can only cite what it can refer to. Give each retrieved chunk a number, and keep the mapping from number to chunk in code:

```java
private String formatContext(List<Document> chunks) {
    StringBuilder sb = new StringBuilder();
    for (int i = 0; i < chunks.size(); i++) {
        Map<String, Object> m = chunks.get(i).getMetadata();
        sb.append("[").append(i + 1).append("] ")
          .append(m.get("title")).append(" > ").append(m.get("heading")).append('\n')
          .append(chunks.get(i).getText()).append("\n\n");
    }
    return sb.toString();
}
```

The model never sees URLs. It only writes numbers like `[2]`, and the server turns each number into a link. This avoids the most common citation bug: a model that invents a plausible-looking URL.

---

### 2. Ask for Cited, Structured Answers

Update the system prompt from [Part 2](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-naive-rag.html) to require citations and an explicit decision on whether the question can be answered:

```java
private static final String SYSTEM_PROMPT = """
        You answer questions about the blog posts on donny-nguyen.github.io.

        Rules:
        - Use only the numbered sources in the context. Do not use prior knowledge.
        - After each sentence that uses a source, cite it with its number in brackets, like [2].
          Cite several sources like [1][3].
        - If the sources do not contain enough information to answer, set answerable to false
          and leave the answer empty. Do not guess.
        - If the sources answer only part of the question, answer that part and say what is missing.
        """;
```

```java
public record GroundedAnswer(boolean answerable, String answer) {}

GroundedAnswer result = chatClient.prompt()
        .user(u -> u.text(USER_PROMPT)
                .param("context", formatContext(chunks))
                .param("question", question))
        .call()
        .entity(GroundedAnswer.class);
```

Structured output makes the refusal decision a boolean field the code can check, instead of a phrase to search for in free text.

---

### 3. Turn Citation Numbers into Links

Parse the citation markers from the answer, drop any number that does not match a source, and build the citation list from the chunks that were actually cited:

```java
public record Citation(int number, String title, String heading, String url) {}

public record AskResponse(String answer, List<Citation> citations, boolean refused) {

    static AskResponse refusal() {
        return new AskResponse("I could not find this in the blog.", List.of(), true);
    }
}
```

```java
private static final Pattern MARKER = Pattern.compile("\\[(\\d+)]");

private List<Citation> citations(String answer, List<Document> chunks) {
    return MARKER.matcher(answer).results()
            .map(m -> Integer.parseInt(m.group(1)))
            .filter(n -> n >= 1 && n <= chunks.size())
            .distinct()
            .sorted()
            .map(n -> toCitation(n, chunks.get(n - 1)))
            .toList();
}

private Citation toCitation(int n, Document chunk) {
    Map<String, Object> m = chunk.getMetadata();
    String heading = (String) m.get("heading");
    return new Citation(n, (String) m.get("title"), heading, m.get("url") + "#" + anchor(heading));
}
```

Also strip invalid markers, such as `[7]` when there are only five sources, from the answer text before returning it. An invalid marker means the model invented a source.

#### Linking to the Section

The heading stored in Part 1 lets a citation link to the exact section instead of the top of a long post. GitHub Pages renders Markdown with kramdown in GitHub-flavored mode, which generates heading IDs in GitHub's style: lowercase, punctuation removed, spaces replaced with hyphens.

```java
static String anchor(String heading) {
    return heading.toLowerCase(Locale.ROOT)
            .replaceAll("[^\\p{L}\\p{N} _-]", "")
            .strip()
            .replace(' ', '-');
}
```

`"3. Receiving Messages"` becomes `3-receiving-messages`. Open one rendered post and inspect a heading's `id` attribute to confirm the rule matches your site. Headings with code or special characters are the usual edge cases.

---

### 4. Three Layers of Refusal

A single "say you don't know" instruction is not enough, because models are trained to be helpful and will often answer anyway. Use three layers, from cheapest to most expensive:

#### Layer 1: Refuse Before Calling the Model

[Part 6](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-reranking.html) suggested logging the top reranker score for every evaluation question. Plot those scores for in-scope and out-of-scope questions, and choose a threshold between the two groups. If the best chunk scores below it, refuse without calling the chat model at all:

```java
public AskResponse ask(String question) {
    List<Document> chunks = retriever.retrieve(question, 5);
    if (chunks.isEmpty() || chunks.get(0).getScore() < minRelevance) {
        return AskResponse.refusal();
    }

    GroundedAnswer result = generate(question, chunks);
    if (!result.answerable()) {
        return AskResponse.refusal();
    }

    List<Citation> citations = citations(result.answer(), chunks);
    if (citations.isEmpty()) {
        return AskResponse.refusal();   // Layer 3: an answer with no valid source is not grounded
    }
    return new AskResponse(stripInvalidMarkers(result.answer(), chunks.size()), citations, false);
}
```

This layer only works with reranker scores. Raw cosine similarity scores do not separate relevant from irrelevant chunks reliably, because unrelated technical text can still be fairly similar. Choose the threshold on the main evaluation set, and confirm it on the held-out set.

#### Layer 2: Let the Model Decide

The `answerable` field catches cases where the chunks look relevant but do not contain the answer. For example, the blog has an SQS post, but not one about SQS pricing.

#### Layer 3: Reject Answers Without Valid Citations

If the model answered but cited nothing valid, the answer cannot be traced to the blog. Treat it as a refusal. You may lose a few correct answers, but you never show an untraceable one.

Spring AI's modular RAG has a related built-in behavior: `ContextualQueryAugmenter`, used by `RetrievalAugmentationAdvisor`, instructs the model not to answer when retrieval returns no documents, unless you set `allowEmptyContext(true)`. Combine it with a similarity threshold on the retriever to get a version of Layer 1.

---

### 5. Measuring Answers, Not Just Retrieval

Retrieval metrics from [Part 3](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-evaluation-set.html) do not cover this part. Add answer-level checks to the evaluation runner. They call the chat model, so run them less often than the retrieval evaluation.

| Metric | How to compute it | Goal |
|---|---|---|
| Refusal rate on out-of-scope questions | Share of `out-of-scope` questions with `refused = true` | High |
| False refusal rate | Share of in-scope questions with `refused = true` | Low |
| Citation accuracy | Share of answers where at least one cited post is in `expected` | High |
| Faithfulness | Share of cited sentences supported by the cited chunk, judged by an LLM | High |

The first three are exact computations. Faithfulness needs a judge. Split the answer into sentences, and for each sentence with a citation, ask a model whether the cited chunk supports it:

```java
record Verdict(boolean supported, String reason) {}

Verdict verdict = judge.prompt()
        .user(u -> u.text("""
                Source:
                {source}

                Claim:
                {claim}

                Is every fact in the claim stated or directly implied by the source?
                """)
                .param("source", citedChunk.getText())
                .param("claim", sentence))
        .call()
        .entity(Verdict.class);
```

An LLM judge has its own errors. Read a sample of its verdicts by hand before trusting the score, and use a different model from the one that wrote the answers if you can. Evaluation with LLM judges is the core of the next stage of the learning path, Stage 5.

The refusal threshold is a trade-off between the first two rows. Raising it lowers wrong answers on out-of-scope questions, and raises false refusals on in-scope ones. Record both for two or three thresholds and choose deliberately.

---

### Summary

- Number the retrieved chunks in the prompt and let the model cite numbers. The server maps numbers to titles and URLs, so the model cannot invent links.
- Use structured output with an `answerable` field, so refusal is a boolean the code checks.
- Parse citation markers, drop invalid ones, and link each citation to the post section using GitHub-style heading anchors.
- Refuse in three layers: a reranker score threshold before calling the model, the model's own `answerable` decision, and rejecting answers with no valid citation.
- Measure refusal rate, false refusal rate, citation accuracy, and faithfulness. Faithfulness needs an LLM judge, which you should spot-check by hand.

## Series

* [Ask My Blog: A Hands-On RAG Project (overview)](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html)
* [Part 1: Ingesting and Chunking Markdown Posts](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-ingestion.html)
* [Part 2: Building a Naive RAG Endpoint](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-naive-rag.html)
* [Part 3: Building a Retrieval Evaluation Set](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-evaluation-set.html)
* [Part 4: Tuning Vector Search in pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-vector-search-tuning.html)
* [Part 5: Adding Hybrid Search with Reciprocal Rank Fusion](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-hybrid-search.html)
* [Part 6: Reranking Retrieved Chunks](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-reranking.html)
* [Part 7: Query Transformation](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-query-transformation.html)
* **Part 8: Citations, Grounding, and Refusing to Answer** (this article)
* [Part 9: Agentic RAG and a Topic Graph](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-agentic-rag.html)
