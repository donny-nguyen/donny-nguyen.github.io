# Ask My Blog, Part 1: Ingesting and Chunking Markdown Posts

> This article is part of the [Ask My Blog: A Hands-On RAG Project with Spring AI and pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html) series.

### Introduction

A RAG system can only answer from what it has indexed, and it can only find what it has chunked well. This first part sets up the project and builds the ingestion pipeline: read every Markdown post, split it into chunks, attach metadata, embed each chunk, and store everything in Postgres with pgvector.

We build two chunkers, one that follows the post's headings and one that cuts fixed-size windows, so that Part 3 can measure which one retrieves better. The theory behind both is in [Document Processing for RAG: Parsing and Chunking](https://donny-nguyen.github.io/2026/11/21/document-processing-for-rag.html). This article is about applying it.

---

### 1. Project Setup

#### Docker Compose

Postgres with the pgvector extension runs in Docker. Spring Boot's Docker Compose support starts it automatically when the application starts.

```yaml
# compose.yaml
services:
  postgres:
    image: pgvector/pgvector:pg17
    environment:
      POSTGRES_DB: askmyblog
      POSTGRES_USER: askmyblog
      POSTGRES_PASSWORD: askmyblog
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

#### Dependencies

Import the Spring AI BOM and add the starters for the model provider and the pgvector store:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-bom</artifactId>
            <version>${spring-ai.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-starter-model-openai</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-starter-vector-store-pgvector</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-docker-compose</artifactId>
        <scope>runtime</scope>
        <optional>true</optional>
    </dependency>
</dependencies>
```

Set `spring-ai.version` to the latest 2.x release listed in the [Spring AI documentation](https://docs.spring.io/spring-ai/reference/).

#### Configuration

```yaml
# src/main/resources/application.yaml
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
      embedding:
        options:
          model: text-embedding-3-small
    vectorstore:
      pgvector:
        initialize-schema: true
        index-type: HNSW
        distance-type: COSINE_DISTANCE
        dimensions: 1536

askmyblog:
  blog-dir: ${BLOG_DIR:../donny-nguyen.github.io}
  site-url: https://donny-nguyen.github.io
  chunking: heading   # heading | fixed
```

With `initialize-schema: true`, Spring AI creates the `vector` extension and a `vector_store` table with four columns: `id` (UUID), `content` (text), `metadata` (JSON), and `embedding` (vector). Every chunk becomes one row.

Bind the custom properties to a record:

```java
@ConfigurationProperties("askmyblog")
public record AskMyBlogProperties(Path blogDir, String siteUrl, String chunking) {}
```

---

### 2. Loading Posts

Posts on this blog are plain Markdown files in `_posts/`, named `YYYY-MM-DD-slug.md`, with the title on the first `#` line and no front matter. The public URL comes from the file name.

```java
public record BlogPost(
        String slug,
        LocalDate date,
        String title,
        String url,
        String category,
        String markdown) {}
```

```java
@Component
public class PostLoader {

    private static final Pattern FILE_NAME =
            Pattern.compile("(\\d{4})-(\\d{2})-(\\d{2})-(.+)\\.md");

    private final AskMyBlogProperties props;
    private final CategoryIndex categories;

    public PostLoader(AskMyBlogProperties props, CategoryIndex categories) {
        this.props = props;
        this.categories = categories;
    }

    public List<BlogPost> loadAll() throws IOException {
        try (Stream<Path> files = Files.list(props.blogDir().resolve("_posts"))) {
            return files.filter(p -> p.toString().endsWith(".md"))
                    .sorted()
                    .map(this::load)
                    .flatMap(Optional::stream)
                    .toList();
        }
    }

    private Optional<BlogPost> load(Path file) {
        Matcher m = FILE_NAME.matcher(file.getFileName().toString());
        if (!m.matches()) {
            return Optional.empty();
        }
        String markdown = readString(file);
        String title = markdown.lines()
                .filter(line -> line.startsWith("# "))
                .findFirst()
                .map(line -> line.substring(2).trim())
                .orElse(m.group(4));
        String url = "%s/%s/%s/%s/%s.html".formatted(
                props.siteUrl(), m.group(1), m.group(2), m.group(3), m.group(4));
        LocalDate date = LocalDate.of(
                Integer.parseInt(m.group(1)), Integer.parseInt(m.group(2)), Integer.parseInt(m.group(3)));
        return Optional.of(new BlogPost(m.group(4), date, title, url, categories.categoryOf(url), markdown));
    }

    private static String readString(Path file) {
        try {
            return Files.readString(file);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }
}
```

#### Deriving a Category from the Index Pages

The posts do not store a category, but the topic index pages (`ai.md`, `java.md`, `spring-framework.md`, and so on) link to every post. Reading those links gives each post a category for free, which Part 4 uses for metadata filters.

```java
@Component
public class CategoryIndex {

    private static final Pattern POST_LINK =
            Pattern.compile("https://donny-nguyen\\.github\\.io/\\d{4}/\\d{2}/\\d{2}/[^)\\s]+\\.html");

    private final Map<String, String> categoryByUrl = new HashMap<>();

    public CategoryIndex(AskMyBlogProperties props) throws IOException {
        try (Stream<Path> pages = Files.list(props.blogDir())) {
            for (Path page : pages.filter(p -> p.toString().endsWith(".md")).toList()) {
                String category = page.getFileName().toString().replace(".md", "");
                Matcher m = POST_LINK.matcher(Files.readString(page));
                while (m.find()) {
                    categoryByUrl.putIfAbsent(m.group(), category);
                }
            }
        }
    }

    public String categoryOf(String url) {
        return categoryByUrl.getOrDefault(url, "uncategorized");
    }
}
```

A post linked from two index pages keeps the first category found. That is good enough for filtering, and the uncategorized count tells you which posts are missing from every index.

---

### 3. Chunker 1: Split by Heading

Blog posts are already organized into sections, and a section usually answers one question. A heading-aware chunker keeps each section together and prefixes it with the post title and section heading, so the chunk still makes sense on its own.

Two details matter in Markdown:

- **Ignore `#` lines inside code fences.** A Python comment or shell prompt in a code block is not a heading.
- **Split long sections further.** Some sections are longer than an embedding should cover. Split them at paragraph boundaries.

```java
public record Chunk(String heading, String text) {}

public interface Chunker {
    List<Chunk> chunk(BlogPost post);
}
```

```java
@Component("heading")
public class HeadingChunker implements Chunker {

    private static final int MAX_CHARS = 2_400;   // roughly 600 tokens

    @Override
    public List<Chunk> chunk(BlogPost post) {
        List<Chunk> chunks = new ArrayList<>();
        String heading = "Introduction";
        StringBuilder section = new StringBuilder();
        boolean inFence = false;

        for (String line : post.markdown().split("\n", -1)) {
            if (line.strip().startsWith("```")) {
                inFence = !inFence;
            }
            boolean isHeading = !inFence && line.matches("#{2,4} .*");
            if (isHeading) {
                addSection(post, heading, section.toString(), chunks);
                heading = line.replaceFirst("#+ ", "").strip();
                section.setLength(0);
            } else if (!line.startsWith("# ")) {   // the title is added as a prefix instead
                section.append(line).append('\n');
            }
        }
        addSection(post, heading, section.toString(), chunks);
        return chunks;
    }

    private void addSection(BlogPost post, String heading, String body, List<Chunk> out) {
        String text = body.replace("\n---\n", "\n").strip();
        if (text.isBlank()) {
            return;
        }
        for (String part : splitByParagraph(text)) {
            out.add(new Chunk(heading, post.title() + " > " + heading + "\n\n" + part));
        }
    }

    private List<String> splitByParagraph(String text) {
        if (text.length() <= MAX_CHARS) {
            return List.of(text);
        }
        List<String> parts = new ArrayList<>();
        StringBuilder current = new StringBuilder();
        for (String paragraph : text.split("\n\n")) {
            if (current.length() + paragraph.length() > MAX_CHARS && !current.isEmpty()) {
                parts.add(current.toString().strip());
                current.setLength(0);
            }
            current.append(paragraph).append("\n\n");
        }
        if (!current.isEmpty()) {
            parts.add(current.toString().strip());
        }
        return parts;
    }
}
```

This simple paragraph split can still cut a long code block in half, because `\n\n` can appear inside a fence. Leave it for now and look at the chunk size report in Section 6. If oversized or broken code chunks show up, treat code fences as unsplittable units.

---

### 4. Chunker 2: Fixed-Size Windows

The fixed-size chunker ignores structure and cuts the post into overlapping windows. It is the baseline that the heading chunker has to beat.

```java
@Component("fixed")
public class FixedSizeChunker implements Chunker {

    private static final int SIZE = 2_000;     // about 500 tokens
    private static final int OVERLAP = 300;    // about 75 tokens

    @Override
    public List<Chunk> chunk(BlogPost post) {
        String text = post.markdown().strip();
        List<Chunk> chunks = new ArrayList<>();
        int start = 0;
        while (start < text.length()) {
            int end = Math.min(start + SIZE, text.length());
            if (end < text.length()) {
                int space = text.lastIndexOf(' ', end);
                if (space > start + SIZE / 2) {
                    end = space;   // do not cut a word in half
                }
            }
            chunks.add(new Chunk("", post.title() + "\n\n" + text.substring(start, end).strip()));
            if (end == text.length()) {
                break;
            }
            start = end - OVERLAP;
        }
        return chunks;
    }
}
```

The sizes are in characters, using the rough rule of four characters per token for English text. That is accurate enough here, because the goal is to compare strategies, not to hit an exact token count.

---

### 5. Storing Chunks with Metadata

Each chunk becomes a Spring AI `Document` with metadata that later parts need:

| Key | Example | Used for |
|---|---|---|
| `post_slug` | `amazon-sqs-in-spring-boot` | Evaluation (Part 3) and deleting old chunks |
| `title` | `Amazon SQS in Spring Boot` | Prompt and citations |
| `url` | `https://donny-nguyen.github.io/2026/12/04/...` | Citations (Part 8) |
| `heading` | `5. Error Handling and Retries` | Citations with section anchors |
| `category` | `event-driven-architecture` | Metadata filters (Part 4) |
| `year` | `2026` | Date filters |
| `chunk_index` | `4` | Ordering and debugging |
| `chunker` | `heading` | Knowing which strategy built the index |

```java
@Service
public class IngestionService {

    private final PostLoader loader;
    private final Map<String, Chunker> chunkers;
    private final VectorStore vectorStore;
    private final AskMyBlogProperties props;

    public IngestionService(PostLoader loader, Map<String, Chunker> chunkers,
                            VectorStore vectorStore, AskMyBlogProperties props) {
        this.loader = loader;
        this.chunkers = chunkers;
        this.vectorStore = vectorStore;
        this.props = props;
    }

    public IngestionReport ingestAll() throws IOException {
        Chunker chunker = chunkers.get(props.chunking());
        IngestionReport report = new IngestionReport();

        for (BlogPost post : loader.loadAll()) {
            List<Chunk> chunks = chunker.chunk(post);
            List<Document> documents = new ArrayList<>();
            for (int i = 0; i < chunks.size(); i++) {
                documents.add(toDocument(post, chunks.get(i), i));
            }
            vectorStore.delete("post_slug == '" + post.slug() + "'");
            vectorStore.add(documents);
            report.record(post, chunks);
        }
        return report;
    }

    private Document toDocument(BlogPost post, Chunk chunk, int index) {
        String id = UUID.nameUUIDFromBytes((post.slug() + "#" + index).getBytes(StandardCharsets.UTF_8))
                .toString();
        return Document.builder()
                .id(id)
                .text(chunk.text())
                .metadata(Map.of(
                        "post_slug", post.slug(),
                        "title", post.title(),
                        "url", post.url(),
                        "heading", chunk.heading(),
                        "category", post.category(),
                        "year", post.date().getYear(),
                        "chunk_index", index,
                        "chunker", props.chunking()))
                .build();
    }
}
```

Three design decisions are worth noting:

- **Deterministic IDs.** The ID is a UUID derived from the slug and chunk number, so re-ingesting a post produces the same IDs instead of duplicates.
- **Delete, then add, per post.** If an edited post now has fewer chunks, the old extra chunks are removed. Switching chunkers is a full re-ingest.
- **The store embeds for you.** `vectorStore.add` calls the embedding model in batches and writes the vectors. You do not call the embedding API yourself.

Expose ingestion with a small endpoint, or run it from a `CommandLineRunner` behind a Spring profile:

```java
@RestController
class IngestController {

    private final IngestionService ingestion;

    IngestController(IngestionService ingestion) {
        this.ingestion = ingestion;
    }

    @PostMapping("/admin/ingest")
    IngestionReport ingest() throws IOException {
        return ingestion.ingestAll();
    }
}
```

---

### 6. Look at the Chunks Before Moving On

Do not trust a chunker you have not looked at. After the first run, check the numbers and read a sample.

```sql
-- chunks per strategy and size distribution
SELECT metadata->>'chunker'                       AS chunker,
       count(*)                                   AS chunks,
       round(avg(length(content)))                AS avg_chars,
       max(length(content))                       AS max_chars,
       count(*) FILTER (WHERE length(content) < 200) AS tiny_chunks
FROM vector_store
GROUP BY 1;

-- read a few random chunks from one post
SELECT metadata->>'heading', left(content, 300)
FROM vector_store
WHERE metadata->>'post_slug' = 'amazon-sqs-in-spring-boot'
ORDER BY (metadata->>'chunk_index')::int;
```

What to look for:

- **Tiny chunks** such as a heading with one sentence under it. They match many queries weakly and add noise. Merge sections shorter than about 200 characters into the next section.
- **Huge chunks** above the limit, which usually come from long code blocks.
- **Broken context**, such as a chunk that starts in the middle of a list or a code block.
- **Uncategorized posts**, which are missing from the index pages.

Write the numbers down. You now have a working index built two ways, and Part 3 will decide which one is better.

---

### Summary

- The project uses Spring Boot, Spring AI's pgvector store, and Postgres in Docker Compose. Spring AI creates the `vector_store` table and embeds documents when you add them.
- The loader reads `_posts/*.md`, takes the title from the `#` line, derives the URL from the file name, and gets a category from the links in the topic index pages.
- The heading chunker keeps sections together, skips `#` lines inside code fences, splits long sections by paragraph, and prefixes each chunk with the post title and heading.
- The fixed-size chunker cuts overlapping windows and serves as the baseline.
- Each chunk is stored with metadata (slug, title, URL, heading, category, year) and a deterministic ID, so re-ingestion is safe.
- Always inspect chunk counts, sizes, and samples before building anything on top of them.

## Series

* [Ask My Blog: A Hands-On RAG Project (overview)](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-rag-project.html)
* **Part 1: Ingesting and Chunking Markdown Posts** (this article)
* [Part 2: Building a Naive RAG Endpoint](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-naive-rag.html)
* [Part 3: Building a Retrieval Evaluation Set](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-evaluation-set.html)
* [Part 4: Tuning Vector Search in pgvector](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-vector-search-tuning.html)
* [Part 5: Adding Hybrid Search with Reciprocal Rank Fusion](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-hybrid-search.html)
* [Part 6: Reranking Retrieved Chunks](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-reranking.html)
* [Part 7: Query Transformation](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-query-transformation.html)
* [Part 8: Citations, Grounding, and Refusing to Answer](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-citations-and-grounding.html)
* [Part 9: Agentic RAG and a Topic Graph](https://donny-nguyen.github.io/2026/12/05/ask-my-blog-agentic-rag.html)
