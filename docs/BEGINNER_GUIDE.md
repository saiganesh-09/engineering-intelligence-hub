# Engineering Intelligence Hub — Beginner's Complete Guide

> A zero-to-understanding guide to the real repository. This guide follows the implementation currently in the repository; it is not a generic tutorial.

**Project:** Engineering Intelligence Hub  
**Frontend:** Next.js 16, React 19, TypeScript  
**Backend:** Python 3.13, FastAPI, SQLAlchemy  
**Database:** PostgreSQL + pgvector in production; SQLite is supported for local development/tests  
**AI workflow:** embeddings → hybrid retrieval → prompt/context construction → LLM response → citations

---

## 1. Start with the purpose

Engineering teams keep important knowledge in many places: PDF documents, Markdown files, source-code repositories, and incident reports. Finding the right information manually can take time.

Engineering Intelligence Hub collects these sources, breaks their contents into searchable pieces, stores those pieces and their embeddings, and lets a developer ask a natural-language question.

Example question:

> Why did the payment service fail after the latest deployment?

The application searches its indexed knowledge, selects relevant chunks, gives those chunks to the language model, and returns an answer with references to the source material. If no useful source is found, the RAG pipeline returns an explicit insufficient-information message instead of pretending it knows.

### Important vocabulary

| Term | Beginner explanation |
|---|---|
| Frontend | The screens and buttons the user interacts with. |
| Backend | The server-side program that validates requests and performs work. |
| API | A defined way for the frontend and backend to communicate. |
| Endpoint / route | One API address, such as `POST /api/chat`. |
| Database | Persistent storage for users, documents, chunks, conversations, and citations. |
| ORM | A tool (SQLAlchemy here) that lets Python objects represent database records. |
| LLM | A large language model that generates text from instructions and context. |
| Embedding | A list of numbers representing the meaning or features of text. |
| Vector search | Finding vectors that are close to a question's vector. |
| RAG | Retrieval-Augmented Generation: retrieve relevant information first, then ask an LLM to answer using it. |
| Chunk | A smaller piece of a large document or source file. |
| Metadata | Extra information about a chunk, such as filename, section, repository, language, or page. |
| SSE | Server-Sent Events: a server-to-browser streaming format. |
| JWT | A signed token used to prove a user has authenticated. |
| RBAC | Role-Based Access Control: permissions depend on the user's role. |

---

## 2. Big-picture architecture

```text
Browser
  |
  | Next.js / React interface
  v
Frontend API client (frontend/lib/api.ts)
  |
  | HTTP request + optional Bearer JWT
  v
FastAPI application (backend/app/main.py)
  |
  +--> Authentication and role checks
  |
  +--> API routers: chat, documents, repositories, incidents,
  |                  search, AI tools, dashboard
  |
  +--> SQLAlchemy database session
  |
  +--> Ingestion pipeline
  |      parse source → split into chunks → create embeddings → save
  |
  +--> RAG pipeline
         embed question → retrieve chunks → rank and deduplicate
         → build numbered context → call LLM → return answer and sources
  |
  v
PostgreSQL + pgvector (production) / SQLite (local and tests)
```

The frontend does not normally connect directly to the database. It calls the backend API. The backend owns database access, authentication, ingestion, retrieval, and AI-provider calls.

---

## 3. Repository map

The README describes this main layout:

```text
engineering-intelligence-hub/
├── frontend/
│   ├── app/                 # Next.js pages and route layouts
│   ├── components/          # Reusable interface components
│   ├── components/ui/       # UI primitives
│   └── lib/                 # API client, types, auth and helpers
├── backend/
│   ├── app/
│   │   ├── api/             # HTTP endpoints
│   │   ├── auth/            # Token and permission logic
│   │   ├── core/            # Configuration and database setup
│   │   ├── models/          # SQLAlchemy database models
│   │   ├── schemas/         # Pydantic input/output validation
│   │   ├── services/        # LLM and embedding provider adapters
│   │   ├── rag/             # Retrieval and answer generation
│   │   ├── ingestion/       # Parsing, chunking and indexing
│   │   └── seed.py          # Demo data setup
│   └── tests/               # Automated backend tests
├── docs/sample/             # Sample engineering documents
├── docker-compose.yml       # Local multi-service setup
├── .env.example             # Environment variable template
└── .github/workflows/       # CI workflow
```

A useful rule for reading the code: **API files receive requests; service/pipeline files do the work; model files describe stored data; schema files validate data.**

---

## 4. Backend startup: `backend/app/main.py`

This is the FastAPI entry point. The command in the README starts the module named `app.main`.

### Imports

- `logging`: writes diagnostic messages to the console or configured log destination.
- `time`: measures request duration and supplies a monotonic clock for rate limiting.
- `defaultdict` and `deque`: hold recent request timestamps for each client.
- `FastAPI`, `Request`, and `status`: create the web application, inspect incoming requests, and use named HTTP status codes.
- `CORSMiddleware`: controls which browser origins may call the API.
- `JSONResponse`: returns structured JSON error responses.
- `app.api...`: imports the endpoint routers.
- `get_settings`: reads application configuration.
- `init_db`: initializes database tables and supported extensions.

### Settings and logging

```python
settings = get_settings()
logging.basicConfig(
    level=logging.DEBUG if settings.debug else logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)
logger = logging.getLogger("eih")
```

1. `get_settings()` loads configuration once and returns the settings object.
2. `logging.basicConfig(...)` chooses DEBUG when debugging is enabled; otherwise it uses INFO.
3. The format adds a timestamp, severity, logger name, and message.
4. `getLogger("eih")` creates a named logger for this application.

### Create the FastAPI app

```python
app = FastAPI(
    title=settings.app_name,
    version="0.1.0",
    docs_url="/docs" if not settings.is_production else None,
)
```

- `FastAPI(...)` creates the server application.
- `title` comes from configuration and appears in API documentation.
- `version` identifies this application version.
- `docs_url` enables Swagger UI at `/docs` outside production. In production it is disabled by this setting.

### CORS

The app builds an allowlist containing the configured frontend URL and local development addresses. `CORSMiddleware` applies that allowlist. The localhost regular expression is enabled only outside production. This matters because browsers enforce cross-origin rules when the frontend and API use different origins.

### Rate limiting middleware

The `rate_limit` middleware runs for paths beginning with `/api/`.

1. It identifies the client IP address.
2. It records the current monotonic timestamp.
3. It removes timestamps older than 60 seconds.
4. If the remaining count has reached `settings.rate_limit_per_minute`, it returns HTTP 429.
5. Otherwise it records this request and calls the next middleware/endpoint.

This is a simple in-memory per-process limiter. In a multi-instance production deployment, a shared store such as Redis would be needed for globally consistent limits.

### Request logging middleware

The `log_requests` middleware records a start time, calls the next handler, calculates elapsed milliseconds, and logs the HTTP method, path, status code, and duration for API requests.

### Exception handlers

- `http_exc_handler`: formats expected HTTP exceptions as JSON with a `detail` field.
- `validation_exc_handler`: formats request validation errors and returns HTTP 422.
- `unhandled_exc_handler`: logs unexpected exceptions and returns a generic HTTP 500 response. It avoids returning internal exception details to the caller.

### Startup and route registration

The startup function creates the storage directory, calls `init_db()`, and attempts demo seeding through `maybe_seed()`. The health endpoint returns a small JSON object. Finally, `app.include_router(...)` registers the authentication, document, repository, incident, chat, search, AI, and dashboard routers.

**Remember:** defining a router in another file does not automatically activate it. `include_router` connects it to the FastAPI application.

---

## 5. Configuration: `backend/app/core/config.py`

The `Settings` class centralizes values that would otherwise be scattered through the source code.

### Key concepts in this file

- `BaseSettings`: Pydantic Settings reads values from environment variables and the configured `.env` file.
- `SettingsConfigDict`: configures the environment filename, encoding, and treatment of extra variables.
- `database_url`: tells SQLAlchemy which database and driver to use.
- `jwt_secret`: secret used to sign authentication tokens. Replace the example value in production.
- `llm_*`: controls the language-model provider, endpoint, model, key, and timeout.
- `embedding_*`: controls the embedding provider, model, and vector dimensions.
- `rag_top_k`: maximum number of final chunks returned by retrieval.
- `rag_candidate_k`: number of candidates considered before final selection.
- `rag_min_score`: minimum merged relevance score accepted by retrieval.
- `storage_dir`: local location for uploaded files and temporary repository clones.
- `max_upload_mb` and `max_repo_mb`: size limits.
- `sync_background`: controls whether indexing runs inline or through FastAPI background tasks.

### Database URL normalization

The `_normalize_db_scheme` field validator converts common `postgresql://` and `postgres://` URLs to `postgresql+psycopg://`. This explicitly selects the psycopg v3 SQLAlchemy driver.

The `_fallback_db_env` model validator checks Vercel-style `POSTGRES_URL_NON_POOLING` and `POSTGRES_URL` environment variables when `DATABASE_URL` is absent.

### Computed settings

- `max_upload_bytes` converts megabytes to bytes because file sizes are measured in bytes.
- `is_production` checks whether the environment name is `prod` or `production`.
- `@lru_cache` on `get_settings()` avoids repeatedly rebuilding the settings object.

**Security:** never commit a real `.env` file, database password, JWT secret, GitHub token, or AI API key. Commit only the placeholder template `.env.example`.

---

## 6. Database setup: `backend/app/core/database.py`

### Engine

`create_engine(...)` creates SQLAlchemy's connection-management object. It is not the same thing as opening one connection for every request.

- `pool_pre_ping=True` checks pooled connections before reuse.
- SQLite receives `check_same_thread=False`, allowing connections to be used in the app's threading model.
- PostgreSQL receives pool sizing and recycling options to reduce problems with idle managed-database connections.

### SQLite pragmas

The connection event runs when SQLite opens a connection. It enables WAL journal mode and a busy timeout. WAL allows readers to coexist more effectively with a writer.

### SessionLocal

`sessionmaker(...)` creates a factory for database sessions. A session is a unit of work used to query and change records.

### Base

`Base(DeclarativeBase)` is the common parent for SQLAlchemy model classes. SQLAlchemy uses its metadata to discover tables.

### get_db

`get_db()` is a generator dependency:

1. Create a session.
2. Yield it to the API endpoint.
3. Close it in `finally`, even if the request fails.

This prevents database sessions from being left open.

### init_db

The function tries to create the PostgreSQL `vector` extension. It then imports the model package so model classes register their tables, and calls `Base.metadata.create_all`.

Note: `create_all` creates missing tables; it is not a full schema migration system. The repository README lists Alembic migrations as a future improvement.

---

## 7. Document upload workflow

The main route is in `backend/app/api/documents.py`, and processing is in `backend/app/ingestion/pipeline.py`.

### Request flow

1. The browser sends a multipart/form-data request to `POST /api/documents/upload`.
2. FastAPI receives the uploaded file and form fields.
3. The route checks the file extension against `SUPPORTED_UPLOAD_EXTENSIONS`.
4. It reads the bytes and rejects an empty or oversized file.
5. It creates a `Document` database record with pending status.
6. It writes the bytes to the configured storage directory.
7. It saves the storage path in the database.
8. It schedules `process_document(document_id)`.
9. The processing function parses the file, chunks the content, embeds the chunks, and stores them.
10. The document status becomes indexed, or failed if an exception occurs.

### Why the route uses `db.flush()`

The new document needs its database ID before the file can be saved under a path such as `storage/documents/<id>.<extension>`. `flush()` sends pending SQL to the database and obtains generated values without committing the entire transaction yet.

### What `process_document` does

- Opens its own database session because it may run after the HTTP request has finished.
- Finds the document by ID.
- Changes its status to processing.
- Calls `parse_file(path, file_type)`.
- Calls `chunk_blocks(parsed.blocks)`.
- Removes old chunks and creates new `Chunk` objects.
- Adds title, filename, file type, and chunk metadata.
- Calls `_embed_chunks` in batches of 64.
- Saves indexed status and metadata.
- On failure, rolls back and records failed status plus an error message.
- Closes the database session in `finally`.

### What chunking means

A very long document is not sent to the LLM as one enormous block. The parser first extracts structured blocks. The chunker groups those blocks into smaller pieces and keeps metadata such as section or page. This makes retrieval more focused and allows citations to point to meaningful locations.

---

## 8. Embeddings: `backend/app/services/embeddings.py`

An embedding converts text into a numeric vector. A question and a relevant source passage should have vectors that are close under the chosen similarity measure.

The project supports three provider styles:

1. **OpenAI-compatible:** sends text to an `/embeddings` endpoint and reads vectors from the JSON response.
2. **Local:** uses Sentence Transformers if that optional dependency is installed.
3. **Hash:** tokenizes text, hashes tokens into a fixed-size vector, and normalizes it. This is deterministic and useful for tests/offline development, but it is not equivalent to a modern semantic embedding model.

### Key code ideas

- `BaseEmbedder` defines the expected interface.
- `embed_texts` converts a list of texts into a list of vectors.
- `embed_query` reuses `embed_texts` for a single question and returns the first vector.
- `HashEmbeddings._vector` creates a vector initialized with zeros, hashes each token to an index, increments that index, and applies L2 normalization.
- `get_embedder()` selects the provider based on settings. If the OpenAI embedding key is empty, it falls back to the hash implementation.

The configured vector dimension must match the database vector column and the selected model's output dimensions.

---

## 9. Hybrid retrieval: `backend/app/rag/retriever.py`

This file finds the most relevant stored chunks for a question.

### Why hybrid search?

- Semantic/vector search can find conceptually related passages even when exact words differ.
- Keyword search can find exact technical terms, identifiers, and names.
- Combining them can be more useful than relying on only one method.

### Retrieval steps

1. Embed the user's question with `get_embedder().embed_query(query)`.
2. Build optional filters for source type, repository, and programming language.
3. Detect the database dialect.
4. On PostgreSQL, run cosine-distance vector search and PostgreSQL full-text search.
5. On other dialects (such as SQLite), calculate cosine similarity and lexical overlap in Python.
6. Merge the scores.
7. Sort by score.
8. Deduplicate chunks from the same source/section/page/symbol.
9. Resolve parent document, code-file, or incident details.
10. Convert records to `RetrievedChunk` objects.
11. Discard results below `rag_min_score`.

### Score calculation

The implementation uses:

```text
combined score = 0.7 × vector score + 0.3 × keyword score
```

The vector signal has more weight than the keyword signal. This is a ranking heuristic, not a probability that an answer is correct.

### Important helper functions

- `_cosine(a, b)`: calculates cosine similarity using dot product divided by vector lengths.
- `_keyword_score(query, content)`: tokenizes the question and content, then measures the fraction of query tokens also found in the content.
- `_resolve_sources(...)`: batch-loads parent records so citations can show readable titles and paths.
- `_to_retrieved(...)`: creates a normalized result with title, path, repository, language, content, snippet, score, and metadata.
- `_filters(...)`: adds database conditions when the user selects filters.
- `find_similar_incidents(...)`: builds a text query from an incident and searches other incident chunks, excluding the incident itself.

---

## 10. RAG orchestration: `backend/app/rag/pipeline.py`

This is the central question-answering workflow.

### `RAGResult`

A dataclass containing:
- `answer`: generated answer text.
- `sources`: retrieved source chunks.
- `insufficient`: whether the system considers the available context insufficient.

### `build_messages`

1. Calls `build_context(sources)` to turn retrieved chunks into numbered source blocks.
2. Inserts that context into the system prompt.
3. Adds up to the last eight history messages.
4. Appends the current question as the user message.
5. Returns the message list in the format expected by chat-completion APIs.

### `answer_question`

1. Calls `retrieve(...)`.
2. If no sources are found, returns the predefined insufficient-information message.
3. Calls `get_llm()` to select the LLM implementation.
4. Calls `llm.generate(...)`.
5. Marks the result insufficient if the generated answer contains the configured fallback phrase.

### `stream_answer`

It performs retrieval first. If there are no sources, it returns an iterator containing the fallback message. Otherwise it returns the LLM's token iterator, the source list, and an insufficient flag.

### `cited_source_indices`

The regular expression finds references such as `[1]` or `[2]` in the answer. It keeps only indices within the valid range of retrieved sources. This helps the chat route record which retrieved sources the answer explicitly cited.

---

## 11. Prompt rules: `backend/app/rag/prompts.py`

The system prompt tells the model how to behave:

- Use only the retrieved engineering sources for facts about the organization's systems.
- Say when the sources do not contain enough information.
- Do not invent filenames, functions, endpoints, incidents, or versions.
- Cite factual claims using numbered source markers such as `[1]`.
- Prefer concise technical Markdown.

`build_context(sources)` loops through the retrieved chunks and creates numbered blocks. It adds repository, path, section, and page details when those metadata values exist. The result is inserted into `RAG_SYSTEM` using `format(context=context)`.

The other prompt constants provide instructions for code explanation, summarization, architecture analysis, incident analysis, and onboarding.

**Important limitation:** prompts guide model behavior; they do not mathematically guarantee that a model can never make a mistake. Retrieval quality, evaluation, and validation still matter.

---

## 12. LLM provider: `backend/app/services/llm.py`

### Provider interface

`BaseLLM` is a Protocol describing two operations:
- `generate(...)`: return a complete answer string.
- `stream(...)`: yield answer text pieces progressively.

### OpenAICompatibleLLM

- The constructor stores the base URL, API key, model, and timeout.
- `_headers()` creates HTTP headers including Bearer authentication.
- `_payload()` creates the JSON request body.
- `generate()` sends a POST request to `/chat/completions`, checks the status, parses the JSON, and returns the assistant content.
- `stream()` opens an HTTP streaming response, reads SSE data lines, parses JSON deltas, and yields text fragments.
- HTTP and unexpected-response errors are converted into `LLMError`.

### MockLLM

When no LLM key is configured, the app can use `MockLLM`. It extracts sentences from supplied context and labels the result as mock output. This allows the rest of the application to be exercised without a paid model API. It is not a full generative AI model.

### `get_llm()`

Returns `MockLLM` when mock mode is selected or no API key is configured. Otherwise it constructs `OpenAICompatibleLLM` from the settings.

---

## 13. Chat API: `backend/app/api/chat.py`

The chat router exposes `POST /api/chat`.

### Authentication and database dependencies

The endpoint uses `Depends(get_db)` to obtain a database session and `Depends(get_current_user)` to require an authenticated user.

### Conversation ownership

`_conversation_or_404` loads a conversation and checks that it belongs to the current user. It returns 404 if it does not exist or belongs to another user. This prevents one user from reading another user's conversation by guessing an ID.

### Conversation history

`_history` selects the newest eight messages, then reverses them so the LLM receives them in chronological order. It limits each message's content length.

### Saving a turn

`_save_turn`:
1. Uses the first question as the conversation title when the title is still “New conversation”.
2. Creates an assistant message.
3. Finds citation indices in the answer.
4. Saves citation records with source identity, title, path, repository, snippet, score, and selected metadata.
5. Commits and refreshes the saved assistant message.

### Non-streaming request

The endpoint saves the user's message, loads history, applies optional source/repository/language filters, calls `answer_question`, saves the assistant answer and citations, and returns a structured `ChatResponse`.

### Streaming request

When `payload.stream` is true:
1. The route calls `stream_answer`.
2. It returns a `StreamingResponse` with media type `text/event-stream`.
3. It sends a `sources` event first.
4. It sends each generated text piece as a data event.
5. It sends an error event if generation fails.
6. It opens a separate database session to save the completed answer and citations, then sends a `done` event with IDs.

The separate session is important because the stream may continue after the original request handler has returned its response object.

---

## 14. Frontend API client: `frontend/lib/api.ts`

### API base URL

`process.env.NEXT_PUBLIC_API_URL` provides the backend URL at build/runtime configuration. If it is missing, local development defaults to `http://localhost:8000`.

### Token helpers

- `TOKEN_KEY` names the local-storage entry.
- `getToken()` returns null during server-side rendering because `window` does not exist there.
- In the browser it reads the token from local storage.
- `setToken(token)` stores a token or removes it when passed null.

### ApiError

This custom error stores the HTTP status and optional validation errors so UI code can show a useful message.

### request<T>

This generic function is the shared HTTP helper:

1. Copies any caller-provided headers.
2. Reads the saved token and adds an Authorization Bearer header when present.
3. Adds JSON content type for non-FormData bodies.
4. Calls `fetch()`.
5. Converts network failures into an `ApiError`.
6. Clears the token and redirects to login for unauthorized protected requests.
7. Parses an error response and throws `ApiError` for non-success status codes.
8. Returns undefined for HTTP 204; otherwise parses JSON as type `T`.

The `<T>` is a TypeScript generic. It lets callers tell TypeScript what response shape they expect; it does not validate the server JSON at runtime.

### api object

The exported `api` object provides convenience methods:
- `api.get<T>(path)`
- `api.post<T>(path, body)`
- `api.patch<T>(path, body)`
- `api.delete<T>(path)`

These all reuse `request<T>`, so token and error handling stay consistent.

### streamChat

This async generator sends a streaming chat request. It reads the response body with a stream reader, decodes bytes into text, separates SSE messages on blank lines, parses each JSON data payload, and yields typed events: sources, token, done, or error.

---

## 15. Chat page: `frontend/app/(app)/chat/page.tsx`

This is a client-side React page. The first line, `"use client"`, tells Next.js that the module uses browser-side React features.

### Main React concepts used here

- `useState`: stores changing UI values such as messages, selected conversation, input, and busy state.
- `useEffect`: runs side effects such as loading conversation history and scrolling to the newest message.
- `useRef`: stores a mutable value or DOM reference without causing a re-render.
- `useCallback`: memoizes a callback function.
- `useQuery`: loads and caches server data through TanStack Query.
- `useQueryClient`: accesses the query cache so it can be refreshed after deletion.
- `useSearchParams`: reads query-string values such as `?c=` and `?q=`.
- `useRouter`: performs Next.js navigation.

### Component breakdown

- `ConversationList` loads the user's conversations, displays them, lets the user select one, starts a new conversation, and deletes an existing conversation.
- `MessageBubble` displays a user or assistant message, renders Markdown, displays citations, and provides copy/regenerate controls.
- `ChatInner` owns the main chat state and orchestration: it loads an existing conversation, scrolls to the bottom, handles a question passed in the URL, sends messages, and consumes streaming events.
- `Suspense` is used around the page content because search-parameter reading may suspend during rendering.

The chat page calls `streamChat` from the shared API client. It does not implement embedding or retrieval itself; those responsibilities remain in the backend.

---

## 16. Authentication and authorization

The authentication dependency in `backend/app/auth/dependencies.py` uses HTTP Bearer credentials.

1. `HTTPBearer` extracts a Bearer token from the Authorization header.
2. `decode_access_token` verifies and decodes the JWT.
3. The token's `sub` claim is used to look up the user.
4. Missing, invalid, expired, or inactive-user credentials cause HTTP 401.
5. `require_roles(*roles)` creates another dependency that checks the current user's role.
6. A user who is authenticated but lacks the required role receives HTTP 403.

Remember the difference:
- **401 Unauthorized:** the request is not properly authenticated.
- **403 Forbidden:** the user is authenticated but does not have permission.

Passwords are hashed by the security/authentication implementation; they should never be stored as plain text.

---

## 17. GitHub repository indexing

The repository ingestion flow follows the same general principle as document ingestion, but it first clones a repository.

1. A repository is registered through its API.
2. The indexing task clones the selected branch into temporary storage.
3. The discovery logic filters unwanted/generated/binary files.
4. Each discovered file is stored as a code-file record.
5. `chunk_code(...)` splits code into searchable pieces, using language-aware structure where supported.
6. Each chunk receives metadata such as repository, path, language, and source URL.
7. Embeddings are created in batches.
8. The repository status is set to completed, or failed if an exception occurs.
9. The temporary clone directory is removed in the cleanup block.

This means the chat system can retrieve knowledge from source code as well as uploaded documents and incidents.

---

## 18. What happens when a user asks a question?

Here is the complete end-to-end sequence:

```text
1. User types a question in the Chat page
2. Chat page calls streamChat() in frontend/lib/api.ts
3. Browser sends POST /api/chat with the JWT
4. FastAPI authenticates the user and checks conversation ownership
5. Chat route stores the user's message and loads recent history
6. RAG pipeline calls retrieve()
7. Embedder converts the question into a vector
8. Retriever searches vector and keyword indexes
9. Retriever merges, ranks, filters, and deduplicates candidates
10. Prompt builder numbers the selected source chunks
11. LLM receives system instructions + source context + chat history + question
12. LLM returns answer text (as a stream when requested)
13. Backend sends sources and answer tokens using SSE
14. Frontend parses the events and updates the visible message
15. Backend saves the assistant response and citation records
16. Frontend receives the done event and refreshes conversation state
```

### Why citations matter

A generated answer alone does not show where its claims came from. The application saves source metadata and citation records so the user can inspect the document, code file, or incident behind an answer. Citations improve traceability, but they do not automatically prove every generated statement is correct.

---

## 19. Run the project locally

### Option A: Docker

From the repository root:

```bash
cp .env.example .env
docker compose up --build
```

The README lists:
- Frontend: http://localhost:3000
- Backend: http://localhost:8000
- API docs (when enabled): http://localhost:8000/docs

### Option B: Local processes

Backend (from repository root):

```bash
cp .env.example .env
cd backend
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate
pip install -r requirements.txt
# Run from repository root as described in the project README:
uvicorn app.main:app --app-dir backend --port 8000
```

Frontend (in a second terminal):

```bash
cd frontend
npm install
npm run dev
```

For SQLite local development, set this in `.env`:

```env
DATABASE_URL=sqlite+pysqlite:///./eih.db
```

If the AI keys are empty, the application can use the mock LLM and hash embeddings. This is useful for understanding the workflow without configuring paid API credentials.

### Useful commands

```bash
# Backend tests
cd backend
python -m pytest tests -q

# Frontend production build
cd frontend
npm run build
```

---

## 20. Environment variables to understand first

| Variable | Meaning |
|---|---|
| `DATABASE_URL` | Database connection string |
| `JWT_SECRET` | Secret used to sign tokens |
| `LLM_PROVIDER` | Selects the chat model implementation |
| `LLM_API_KEY` | Credential for the chat model API |
| `LLM_MODEL` | Model name sent to the provider |
| `EMBEDDING_PROVIDER` | Selects the embedding implementation |
| `EMBEDDING_API_KEY` | Credential for embedding API |
| `EMBEDDING_MODEL` | Embedding model name |
| `EMBEDDING_DIMENSIONS` | Number of values in each vector |
| `NEXT_PUBLIC_API_URL` | Backend URL used by the frontend |
| `FRONTEND_URL` | Frontend origin allowed by CORS |
| `MAX_UPLOAD_MB` | Maximum document upload size |
| `RATE_LIMIT_PER_MINUTE` | Per-client API request limit |

Do not paste real credentials into GitHub issues, README files, screenshots, or public chat messages.

---

## 21. Beginner interview explanation

**Question: What is Engineering Intelligence Hub?**

Answer: “Engineering Intelligence Hub is a full-stack AI-powered knowledge platform for software engineering teams. It indexes technical documents, GitHub repositories, and incident reports. When a developer asks a question, the backend retrieves relevant chunks using hybrid vector and keyword search, sends the retrieved context to an LLM through a RAG pipeline, and returns a source-cited answer.”

**Question: What is RAG?**

Answer: “RAG means Retrieval-Augmented Generation. Instead of asking the LLM to answer only from its training knowledge, the application first searches its own knowledge base for relevant information. It then adds that information to the prompt so the model can generate an answer grounded in the retrieved sources.”

**Question: Why use embeddings?**

Answer: “Embeddings represent text as numeric vectors. The system embeds documents and questions so it can compare them mathematically and retrieve semantically related content.”

**Question: Why hybrid retrieval?**

Answer: “Vector search is useful for meaning-based matching, while keyword search helps with exact terms such as function names, service names, and error identifiers. The project combines both signals and ranks the results.”

**Question: Why FastAPI?**

Answer: “FastAPI provides Python API routes, request validation, dependency injection, and automatic interactive API documentation. It connects the frontend with the ingestion, database, authentication, and RAG services.”

**Question: Why stream the answer?**

Answer: “Streaming lets the frontend display generated text as it arrives instead of waiting for the entire response. The project uses Server-Sent Events to send source information, text chunks, errors, and a completion event.”

**Question: What happens if there is no relevant source?**

Answer: “The retrieval pipeline returns no usable chunks, and the RAG pipeline responds with an explicit insufficient-information message rather than calling the model with empty evidence.”

**Question: Does mock mode mean the whole application is fake?**

Answer: “No. In mock mode, ingestion, chunking, storage, retrieval, and citation workflows still execute. The LLM generation is replaced with a deterministic extractive mock, and hash embeddings replace a semantic embedding provider.”

---

## 22. Recommended learning order

Do not try to memorize every folder at once. Learn the project in this order:

1. Understand the browser → frontend → API → database picture.
2. Read `frontend/app/layout.tsx` and the chat page.
3. Read `frontend/lib/api.ts` to understand HTTP requests and streaming.
4. Read `backend/app/main.py` to understand application startup and router registration.
5. Read `backend/app/core/config.py` and `database.py`.
6. Read `backend/app/api/chat.py` to understand the request lifecycle.
7. Read `backend/app/rag/pipeline.py` and `prompts.py`.
8. Read `backend/app/rag/retriever.py`.
9. Read `backend/app/services/embeddings.py` and `llm.py`.
10. Read the ingestion parsers and chunker.
11. Read models and schemas to understand stored data and validation.
12. Run the app, upload a sample document, index a repository, and ask a question.
13. Read tests to see expected behavior and edge cases.

For every function you study, be able to answer:
- What problem does it solve?
- What are its inputs?
- What does it return?
- Which other function calls it?
- Does it read or write the database?
- What happens if it fails?

---

## 23. Accuracy and scope note

This guide explains the actual files inspected in the repository, including the application entry point, configuration, database setup, document upload and ingestion, retriever, RAG pipeline, prompts, LLM and embedding adapters, chat API, authentication dependency, frontend API client, root layout, and chat page.

It is not a literal annotation of every line in every source file. The repository also contains additional routers, schemas, models, parsers, chunking logic, GitHub integration, UI components, and tests. Those files should be documented in subsequent focused walkthroughs using their exact current source, rather than inventing explanations for files that have not been inspected.

The code can change after this guide is written. When implementation and documentation differ, the source code in the repository is authoritative.
