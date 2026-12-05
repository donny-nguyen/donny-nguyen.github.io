# Ask My Blog, Part 3: Building a Retrieval Evaluation Set

> This article is part of the [Ask My Blog: A Hands-On RAG Project with Spring AI and pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html) series.

### Introduction

After [Part 2](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-naive-rag.html), the assistant answers questions, and some of the answers are wrong. Every later part promises to fix part of that: a better index, hybrid search, reranking, query rewriting. Without a measurement, each of those changes is a guess. A change that fixes the question you tried can quietly break five you did not try.

This part builds the most important piece of the project: a fixed set of questions, each labeled with the post that should answer it, and a harness that measures **recall@k** and **mean reciprocal rank (MRR)** for any `Retriever`. It runs in seconds, costs almost nothing, and turns "it feels better" into a number.

---

### 1. Why Evaluate Retrieval Separately

A RAG answer can be wrong for two reasons: retrieval missed the right content, or the model misused it. Evaluating the final answers mixes both and needs an LLM judge or a human for every run.

Retrieval evaluation is simpler:

- **It is deterministic.** Given the same index and question, retrieval returns the same chunks, so two runs are comparable.
- **It is cheap.** It needs one embedding call per question and no chat model calls.
- **It sets the ceiling.** If the right chunk is not retrieved, no prompt can produce a grounded answer.

Answer quality still matters, and Part 8 adds checks for it. But for Parts 4 to 7, which all change retrieval, retrieval metrics are the right tool.

---

### 2. Writing the Questions

Write 30 to 50 questions by hand. Because you know the blog, labeling each question with the right post takes a few seconds. Store them as JSON next to the code, under version control:

```json
[
  {
    "id": "q01",
    "question": "What is the default visibility timeout of an SQS queue?",
    "expected": ["aws-sqs-learning-roadmap", "amazon-sqs-in-spring-boot"],
    "type": "fact"
  },
  {
    "id": "q02",
    "question": "What does @SqsListener do?",
    "expected": ["amazon-sqs-in-spring-boot"],
    "type": "exact-term"
  },
  {
    "id": "q03",
    "question": "Compare Flyway and Liquibase for database migrations.",
    "expected": ["database-schema-migration", "database-integration"],
    "type": "comparison"
  },
  {
    "id": "q04",
    "question": "How can I tell which classes in another package can see my method?",
    "expected": ["java-access-modifiers"],
    "type": "paraphrase"
  },
  {
    "id": "q05",
    "question": "How do I tune garbage collection for a Go service?",
    "expected": [],
    "type": "out-of-scope"
  }
]
```

`expected` lists post slugs, not chunk IDs. Chunk IDs change whenever the chunker changes, and Part 1 builds two chunkers. Post-level labels stay valid for every configuration.

#### A Good Mix of Question Types

Spread the questions across the failure modes you saw in Part 2. A useful split for 40 questions:

| Type | Count | What it tests |
|---|---|---|
| `fact` | 12 | A fact stated in one post |
| `paraphrase` | 8 | The question uses different words from the post, so keyword matching fails |
| `exact-term` | 8 | Class names, annotations, CLI flags, error messages |
| `comparison` | 5 | The answer needs two topics or two posts |
| `follow-up` | 2 | Questions that only make sense after a previous one (used in Part 7) |
| `out-of-scope` | 5 | The blog does not cover it, and the system should refuse (used in Part 8) |

Rules that keep the set honest:

- **Write questions the way a reader would ask them**, not by copying a sentence from the post. Copied sentences make every retriever look great.
- **Write the set before tuning, and freeze it.** If you add questions only when a fix works, the set measures your fixes, not the system.
- **Keep a separate held-out set** of 10 questions that you look at only at the end of the project. If the main score improves a lot but the held-out score does not, you have overfit to your own questions.

---

### 3. The Metrics

Retrieval returns chunks, but the labels are posts. The harness first maps the ranked chunks to a ranked list of distinct posts, keeping the first position of each post.

**Recall@k** asks: of the posts that should have been found, what fraction appear in the top k?

```text
recall@k = |expected ∩ top-k posts| / |expected|
```

For a question with one expected post, recall@5 is either 1 or 0. The overall score is the average over all questions that have expected posts.

**Reciprocal rank** rewards finding the right post early:

```text
RR = 1 / (rank of the first expected post), or 0 if none is found
MRR = average of RR over all questions
```

A first-place hit scores 1.0, second place scores 0.5, fifth place scores 0.2. MRR matters because the model pays more attention to the first chunks in its context, and because Part 6 will cut the list down to the top few.

Measure recall at two depths: **recall@5** (what the model sees) and **recall@20** (what a reranker could see). The gap between them tells you whether reranking in Part 6 has room to help.

---

### 4. The Evaluation Harness

```java
public record EvalQuestion(String id, String question, List<String> expected, String type) {}

public record EvalResult(String id, String type, double recallAt5, double recallAt20,
                         double reciprocalRank, List<String> topPosts) {}
```

```java
@Component
public class RetrievalEvaluator {

    public List<EvalResult> evaluate(Retriever retriever, List<EvalQuestion> questions) {
        return questions.stream()
                .filter(q -> !q.expected().isEmpty())   // out-of-scope questions are scored in Part 8
                .map(q -> evaluate(retriever, q))
                .toList();
    }

    private EvalResult evaluate(Retriever retriever, EvalQuestion q) {
        List<String> posts = distinctPosts(retriever.retrieve(q.question(), 20));
        return new EvalResult(q.id(), q.type(),
                recall(posts, q.expected(), 5),
                recall(posts, q.expected(), 20),
                reciprocalRank(posts, q.expected()),
                posts.subList(0, Math.min(5, posts.size())));
    }

    static List<String> distinctPosts(List<Document> chunks) {
        return chunks.stream()
                .map(d -> (String) d.getMetadata().get("post_slug"))
                .distinct()
                .toList();
    }

    static double recall(List<String> posts, List<String> expected, int k) {
        List<String> top = posts.subList(0, Math.min(k, posts.size()));
        long found = expected.stream().filter(top::contains).count();
        return (double) found / expected.size();
    }

    static double reciprocalRank(List<String> posts, List<String> expected) {
        for (int i = 0; i < posts.size(); i++) {
            if (expected.contains(posts.get(i))) {
                return 1.0 / (i + 1);
            }
        }
        return 0.0;
    }
}
```

The harness retrieves 20 chunks once and computes both depths from the same list. Note that the top 5 *posts* may come from more than 5 chunks, because several chunks can belong to one post. That is intended: the question is whether the right post shows up near the top.

#### Running It and Saving Results

Run the evaluation from a `CommandLineRunner` under an `eval` profile, so it uses the real beans and configuration:

```java
@Component
@Profile("eval")
class EvalRunner implements CommandLineRunner {

    private final RetrievalEvaluator evaluator;
    private final Retriever retriever;
    private final JsonMapper json;

    EvalRunner(RetrievalEvaluator evaluator, Retriever retriever, JsonMapper json) {
        this.evaluator = evaluator;
        this.retriever = retriever;
        this.json = json;
    }

    @Override
    public void run(String... args) throws Exception {
        String label = args.length > 0 ? args[0] : "unnamed";
        List<EvalQuestion> questions = List.of(
                json.readValue(Path.of("eval/questions.json").toFile(), EvalQuestion[].class));

        List<EvalResult> results = evaluator.evaluate(retriever, questions);
        writeCsv(Path.of("eval/results", Instant.now().toString().replace(':', '-') + "-" + label + ".csv"),
                 results);
        printSummary(label, results);
    }

    private void printSummary(String label, List<EvalResult> results) {
        System.out.printf("%-20s recall@5=%.2f recall@20=%.2f MRR=%.2f%n", label,
                avg(results, EvalResult::recallAt5),
                avg(results, EvalResult::recallAt20),
                avg(results, EvalResult::reciprocalRank));
        results.stream().collect(Collectors.groupingBy(EvalResult::type))
                .forEach((type, rs) -> System.out.printf("  %-12s recall@5=%.2f MRR=%.2f (n=%d)%n",
                        type, avg(rs, EvalResult::recallAt5), avg(rs, EvalResult::reciprocalRank), rs.size()));
    }

    private static double avg(List<EvalResult> rs, ToDoubleFunction<EvalResult> f) {
        return rs.stream().mapToDouble(f).average().orElse(0);
    }

    // writeCsv writes one row per question: id, type, recall@5, recall@20, RR, top posts
}
```

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=eval -Dspring-boot.run.arguments=naive-heading
```

Spring Boot 4 uses Jackson 3, whose `JsonMapper` is the auto-configured JSON bean. On Spring Boot 3, inject an `ObjectMapper` instead.

---

### 5. The First Comparison: Heading Versus Fixed Chunks

Now answer the question left open in [Part 1](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-ingestion.html). Ingest with `askmyblog.chunking=heading`, run the evaluation, then re-ingest with `fixed` and run it again. Record the results in a table like this one:

| Configuration | Recall@5 | Recall@20 | MRR | Exact-term recall@5 | Comparison recall@5 |
|---|---|---|---|---|---|
| Naive, fixed chunks | | | | | |
| Naive, heading chunks | | | | | |

Fill it in with your own numbers. Do not expect a large difference on every slice. Structure-aware chunking usually helps most on questions that match one section, and helps less on exact-term questions, which are a weakness of the embedding rather than the chunk.

Keep the better chunker for the rest of the series, and add one row to this table at the end of each part.

---

### 6. Read the Failures, Not Just the Averages

The average is for comparing runs. The failures are for deciding what to build next. After each run, list the questions with RR = 0 and look at what was retrieved instead:

- **The right post is at rank 6 to 20.** Retrieval is close. Reranking (Part 6) is likely to help.
- **An exact term is in the question, and the post that defines it is missing.** Hybrid search (Part 5) is likely to help.
- **The question uses different words than the post.** Query rewriting or HyDE (Part 7) is likely to help.
- **The top results are all from one post for a comparison question.** Decomposition (Part 7) is likely to help.
- **The label is wrong.** It happens. Fix the label, and write down that you did.

---

### Summary

- Measure retrieval on its own, because it is deterministic, cheap, and sets the ceiling for answer quality.
- Write 30 to 50 realistic questions, labeled with the expected post slugs, across question types: fact, paraphrase, exact term, comparison, follow-up, and out-of-scope. Freeze the set and keep a small held-out set.
- Recall@k measures whether the right posts are in the top k. MRR measures how high the first right post ranks. Track recall@5, recall@20, and MRR.
- The harness takes any `Retriever`, saves one CSV per run, and prints scores per question type.
- Use the harness to choose between the heading and fixed-size chunkers, and add one row to the results table after every later part.
- Read the failed questions after every run. Their pattern tells you which technique to try next.

## Series

* [Ask My Blog: A Hands-On RAG Project (overview)](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html)
* [Part 1: Ingesting and Chunking Markdown Posts](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-ingestion.html)
* [Part 2: Building a Naive RAG Endpoint](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-naive-rag.html)
* **Part 3: Building a Retrieval Evaluation Set** (this article)
* [Part 4: Tuning Vector Search in pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-vector-search-tuning.html)
* [Part 5: Adding Hybrid Search with Reciprocal Rank Fusion](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-hybrid-search.html)
* [Part 6: Reranking Retrieved Chunks](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-reranking.html)
* [Part 7: Query Transformation](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-query-transformation.html)
* [Part 8: Citations, Grounding, and Refusing to Answer](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-citations-and-grounding.html)
* [Part 9: Agentic RAG and a Topic Graph](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-agentic-rag.html)
