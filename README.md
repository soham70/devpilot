# DevPilot

DevPilot is a codebase assistant that lets developers connect GitHub repositories, index source code, and ask questions grounded in that code. It combines a Next.js web client with a Spring Boot backend, PostgreSQL and pgvector storage, GitHub APIs, and OpenAI models.

## What it does

- Signs users in with GitHub OAuth and stores the GitHub access token encrypted in the application database.
- Synchronizes repositories the signed-in user can access and shows their indexing state.
- Indexes eligible repository files asynchronously, splits source into chunks, creates embeddings, and stores them in pgvector.
- Provides a chat interface and a backend RAG pipeline intended to retrieve relevant code, stream an answer, and attach file citations.

### Implementation status

| Capability | Status in this checkout |
| --- | --- |
| GitHub sign-in and current-user lookup | Implemented through Spring Security OAuth and `/api/auth/me`. |
| Repository synchronization and ownership checks | Implemented by the repository API and service layer. |
| Asynchronous indexing and progress | Implemented; the browser polls repository status while indexing. |
| RAG chat UI and backend service pipeline | Partially wired. The UI calls `/api/chat/...`, and the backend has `ChatService` and AI pipeline classes, but this checkout has no chat REST controller. Those chat requests therefore are not currently exposed by the backend. |

The chat service flow below documents the code that exists, not a claim that the current chat UI can complete an HTTP request successfully. An HTTP controller must connect those routes to `ChatService` before chat is end-to-end.

## Application architecture

The application is a web client and a Spring Boot modular monolith. PostgreSQL stores user, repository, and chat metadata; pgvector stores embedded code chunks. GitHub provides OAuth and repository content, while OpenAI provides embeddings and chat completions.

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are -->|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart TD
    subgraph ClientLayer["Client"]
        appDeveloper["Developer"]
        appNext["Next.js application"]
    end
    subgraph BackendLayer["Backend"]
        appSecurity["Spring Security and OAuth"]
        appControllers["Auth and repository controllers"]
        appServices["User and repository services"]
        appAi["Indexing and RAG services"]
    end
    subgraph DataLayer["Data"]
        appPostgres[("PostgreSQL and pgvector")]
    end
    subgraph ExternalLayer["External services"]
        appGitHub["GitHub OAuth and REST API"]
        appOpenAI["OpenAI chat and embeddings"]
    end

    appDeveloper -->|"uses"| appNext
    appNext -->|"REST and session requests"| appControllers
    appNext -->|"OAuth redirect"| appSecurity
    appSecurity -->|"authorization and profile"| appGitHub
    appControllers -->|"delegates"| appServices
    appServices -->|"reads and writes metadata"| appPostgres
    appServices -->|"syncs repositories"| appGitHub
    appControllers -->|"starts asynchronous indexing"| appAi
    appAi -->|"reads and writes vectors and status"| appPostgres
    appAi -->|"reads repository source"| appGitHub
    appAi -->|"creates embeddings and chat completions"| appOpenAI
```

### Feature flow: GitHub sign-in

1. The login page sends the browser to the backend OAuth authorization route.
2. Spring Security redirects the user to GitHub and handles the OAuth callback.
3. `GithubOAuth2UserService` loads the GitHub profile and calls `UserService`.
4. `UserService` upserts the user and encrypts the access token using the configured text encryptor.
5. On success, the backend redirects to `/auth/callback`; the client calls `/api/auth/me` and then opens the dashboard.

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are -->|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart TD
    authDeveloper["Developer"] -->|"opens"| authLogin["Login page"]
    authLogin -->|"redirects to OAuth"| authBackend["Spring Security OAuth"]
    authBackend -->|"authorizes user"| authGitHub["GitHub"]
    authGitHub -->|"returns profile and token"| authOAuthUser["GithubOAuth2UserService"]
    authOAuthUser -->|"upserts user and encrypts token"| authUserService["UserService"]
    authUserService -->|"persists user"| authDatabase[("PostgreSQL")]
    authBackend -->|"redirects after sign-in"| authCallback["Client auth callback"]
    authCallback -->|"loads current user"| authMe["GET /api/auth/me"]
    authMe -->|"shows workspace"| authDashboard["Repository dashboard"]
```

### Feature flow: repository discovery and synchronization

The dashboard first loads saved repositories. If the saved list is empty, or the user requests a refresh, it asks the backend to synchronize with GitHub. The backend checks the authenticated user, decrypts that user's GitHub token, fetches repository pages, and upserts the results.

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are -->|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart TD
    syncDashboard["Repository dashboard"] -->|"loads list"| syncHook["useRepos hook"]
    syncHook -->|"reads saved list"| syncStored["GET /api/repos with refresh false"]
    syncStored -->|"empty list or manual refresh"| syncApi["GET /api/repos with refresh true"]
    syncApi -->|"authenticates request"| syncController["RepoController"]
    syncController -->|"delegates synchronization"| syncService["RepoService"]
    syncService -->|"loads and decrypts user token"| syncUser["UserService"]
    syncService -->|"lists accessible repositories"| syncGitHub["GitHub REST API"]
    syncGitHub -->|"repository metadata"| syncService
    syncService -->|"upserts metadata"| syncDatabase[("PostgreSQL")]
    syncDatabase -->|"saved records"| syncService
    syncService -->|"maps response DTOs"| syncController
    syncController -->|"returns repository list"| syncDashboard
```

### Feature flow: repository indexing

Indexing starts with `POST /api/repos/{id}/index` and returns an accepted response. A bounded asynchronous executor then reads the GitHub tree and file contents, filters and chunks eligible files, and writes embedding-backed documents to pgvector in batches. The UI polls `GET /api/repos/{id}/status` while the repository is in the `INDEXING` state.

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are -->|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart TD
    indexUser["Developer"] -->|"starts indexing"| indexClient["Repository dashboard"]
    indexClient -->|"POST /api/repos/id/index"| indexController["RepoController"]
    indexController -->|"checks ownership and sets INDEXING"| indexService["IndexingService"]
    indexService -->|"submits background task"| indexWorker["Index worker"]
    indexWorker -->|"reads branch tree and source files"| indexGitHub["GitHub REST API"]
    indexWorker -->|"filters and splits source"| indexChunker["CodeFileFilter and CodeChunker"]
    indexChunker -->|"batches documents"| indexVectorStore["Spring AI VectorStore"]
    indexVectorStore -->|"requests embeddings"| indexOpenAI["OpenAI embeddings"]
    indexVectorStore -->|"stores vectors and metadata"| indexPgVector[("PostgreSQL with pgvector")]
    indexWorker -->|"updates status and progress"| indexDatabase[("PostgreSQL metadata")]
    indexClient -->|"polls status"| indexStatus["GET /api/repos/id/status"]
    indexStatus -->|"returns progress or final state"| indexClient
```

The status lifecycle is `PENDING` → `INDEXING` → `READY` or `FAILED`. The indexer skips excluded or oversized files, periodically pauses between GitHub file requests, and records progress and an error summary for failed indexing.

### Feature flow: code question answering

The backend RAG components implement this intended path: verify the session and indexed repository, retrieve up to eight similar chunks for that repository, construct prompts, stream model tokens as server-sent events, and persist the completed assistant message and citations.

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are -->|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart TD
    ragUi["Chat UI"] -->|"currently calls unmapped /api/chat routes"| ragGap["Chat REST controller is absent"]
    ragService["ChatService pipeline"] -->|"checks session and repository readiness"| ragRepo["RepoService"]
    ragService -->|"retrieves repository-scoped chunks"| ragRetriever["CodeContextRetriever"]
    ragRetriever -->|"similarity search top eight"| ragVectors[("pgvector")]
    ragRetriever -->|"returns context and citations"| ragPrompt["ChatPromptBuilder"]
    ragPrompt -->|"system and user prompts"| ragStream["ChatStreamHandler"]
    ragStream -->|"streams tokens and completion"| ragModel["OpenAI chat model"]
    ragStream -->|"persists completed assistant answer"| ragMessages[("PostgreSQL chat messages")]
    ragStream -->|"formats citation metadata"| ragCitations["CitationMapper"]
```

`ChatService` and the stream client agree on event types such as `user_message`, `token`, `assistant_message`, and `done`. However, no backend controller currently maps the frontend's `/api/chat/sessions...` routes to this service. Treat the diagram as the implemented service pipeline behind a missing HTTP adapter.

## Code flow and main components

| Area | Entry point | Main flow |
| --- | --- | --- |
| Client authentication | [`client/app/login/page.tsx`](./client/app/login/page.tsx), [`client/app/auth/callback/page.tsx`](./client/app/auth/callback/page.tsx) | Login → GitHub OAuth → current-user query → protected dashboard. |
| Client repository UI | [`client/components/dashboard/repo-dashboard.tsx`](./client/components/dashboard/repo-dashboard.tsx), [`client/hooks/use-repos.ts`](./client/hooks/use-repos.ts) | React Query loads, refreshes, and polls repository/index state. |
| HTTP client | [`client/lib/api.ts`](./client/lib/api.ts), [`client/lib/stream-chat.ts`](./client/lib/stream-chat.ts) | Shared JSON API calls and the chat SSE parser. |
| Auth API | [`backend/src/main/java/devPilot/backend/config/SecurityConfig.java`](./backend/src/main/java/devPilot/backend/config/SecurityConfig.java), [`backend/src/main/java/devPilot/backend/controllers/AuthController.java`](./backend/src/main/java/devPilot/backend/controllers/AuthController.java) | OAuth login, session security, current-user lookup, and logout. |
| Repository API | [`backend/src/main/java/devPilot/backend/controllers/RepoController.java`](./backend/src/main/java/devPilot/backend/controllers/RepoController.java), [`backend/src/main/java/devPilot/backend/services/RepoService.java`](./backend/src/main/java/devPilot/backend/services/RepoService.java) | Ownership validation, GitHub synchronization, repository responses, and index status. |
| Indexing | [`backend/src/main/java/devPilot/backend/services/indexing/IndexingService.java`](./backend/src/main/java/devPilot/backend/services/indexing/IndexingService.java) | GitHub tree → file filter → chunker → vector store → progress state. |
| RAG services | [`backend/src/main/java/devPilot/backend/services/ChatService.java`](./backend/src/main/java/devPilot/backend/services/ChatService.java), [`backend/src/main/java/devPilot/backend/services/ai/CodeContextRetriever.java`](./backend/src/main/java/devPilot/backend/services/ai/CodeContextRetriever.java), [`backend/src/main/java/devPilot/backend/services/ai/ChatStreamHandler.java`](./backend/src/main/java/devPilot/backend/services/ai/ChatStreamHandler.java) | Session checks → retrieval → prompt construction → SSE generation and persistence. No HTTP controller currently exposes these services. |

## Technology stack

| Layer | Technology | Version or configuration | Purpose |
| --- | --- | --- | --- |
| Frontend | Next.js, React, TypeScript | 16.2.12, 19.2.4, TypeScript 5 | Dashboard, OAuth callback, repository views, and chat UI. |
| Frontend data | TanStack Query | 5.x | Client-side API state, caching, mutations, and status polling. |
| Backend | Java, Spring Boot | Java 21, Spring Boot 4.2.0 | REST APIs, OAuth/session security, and business services. |
| AI integration | Spring AI | 2.1.0 | OpenAI chat and embedding models, plus vector-store integration. |
| Relational and vector storage | PostgreSQL, pgvector | PostgreSQL 16 image | Application metadata and semantic code search. |
| Source provider | GitHub OAuth and REST API | GitHub API version 2022-11-28 | User authorization, repository synchronization, and source retrieval. |
| AI provider | OpenAI | `gpt-4o-mini`, `text-embedding-3-small` | Chat completion and code embeddings. A funded API account is needed for API calls. |

## Run locally

### Prerequisites

- JDK 21
- Node.js supported by Next.js 16 and npm
- Docker Compose
- A GitHub OAuth app and an OpenAI API key for OAuth, embeddings, and AI responses

### Configure secrets

Create `backend/application-local.properties` and keep it out of version control. The backend imports this file optionally when launched from the `backend` directory. Add local values for:

```properties
app.github-oauth.enabled=true
spring.security.oauth2.client.registration.github.client-secret=<GitHub OAuth client secret>
spring.ai.openai.api-key=<OpenAI API key>
app.token-encryptor-password=<strong local encryption password>
app.token-encryptor-salt=<valid encryption salt>
```

Set `GITHUB_CLIENT_ID` to the OAuth app's client ID if the configured default is not the one you intend to use. Configure the GitHub OAuth callback URL as `http://localhost:8080/login/oauth2/code/github`. Never commit real credentials or paste them into issues or documentation.

The backend defaults to the Compose PostgreSQL service at `localhost:5434` with database `devpilot`. `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` can override those defaults. The default frontend URL and CORS origin are `http://localhost:3000`.

### Start the database and backend

From the repository root, start PostgreSQL:

```powershell
docker compose up -d postgres
```

In a separate terminal, run the backend from its directory so the optional local properties file is found:

```powershell
Set-Location backend
.\mvnw.cmd spring-boot:run
```

The backend listens on port `8080`.

### Start the frontend

In another terminal:

```powershell
Set-Location client
npm ci
$env:NEXT_PUBLIC_API_BASE_URL = "http://localhost:8080"
npm run dev
```

Open `http://localhost:3000`. If the frontend and backend use different origins, update `APP_FRONTEND_URL` and `APP_CORS_ALLOWED_ORIGINS` for the backend and use the matching API base URL in the client.

### Validation commands

```powershell
# Backend
Set-Location backend
.\mvnw.cmd test

# Frontend
Set-Location ..\client
npm run lint
npx tsc --noEmit
```

## Repository layout

```text
backend/
  src/main/java/devPilot/backend/
    config/          Spring Security, CORS, crypto, async configuration
    controllers/     Auth and repository REST controllers
    entity/          User, repository, chat session, and message records
    repository/      Spring Data JPA repositories
    security/        OAuth user mapping and current-user access
    services/        User, repository, and chat orchestration
    services/ai/     Retrieval, prompt, citation, and streaming components
    services/github/ GitHub REST client and rate-limit pacing
    services/indexing/ File filtering, chunking, and async indexing
client/
  app/               Next.js routes and page entry points
  components/        Dashboard, chat, layout, and shared UI
  hooks/             React Query hooks for auth, repos, and chat
  lib/               API client, query keys, and SSE parsing
docker/
  postgres/          PostgreSQL extension initialization
```

