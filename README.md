# Syntra
### An AI build advisor that turns an initial idea into a working project brief.

A conversational product experience for exploring a software idea, comparing service directions and shaping a first release. The repository combines a React interface, an Express API, a structured LLM response pipeline and persistent PostgreSQL records in a TypeScript workspace.

[Explore the live experience](https://syntra.digitalprodigy.dev) · [API contract](lib/api-spec/openapi.yaml) · [Advisor implementation](artifacts/api-server/src/lib/advisor-ai.ts) · [Frontend](artifacts/digital-prodigy)

---

## From conversation to project direction

The journey begins with an open-ended conversation. The advisor responds at a chosen depth, extracts established information into a structured brief and suggests potential next questions. The resulting brief can also be edited directly.

| Experience | What the repository implements |
| --- | --- |
| **Discover** | Conversation with concise, detailed and deep-dive response modes. |
| **Solutions** | Four curated service areas returned by the API, from AI SaaS to product UI. |
| **Project brief** | Objective, service, proposed solution, requirements, integrations, budget, timeline and next step. |
| **Contact** | Links to the studio’s published contact options; no calendar booking integration. |
| **Voice concept** | An animated voice console and a session placeholder. Audio and real-time transport are not connected in this source snapshot. |

The intended result is a more useful starting point for a human project discussion—not an automatically validated specification or a promise of cost, delivery or production readiness.

## How it works

```mermaid
flowchart TD
    V["Visitor"] --> UI["React + Vite interface"]
    UI --> C["Generated React API client"]
    C --> API["Express advisor API"]
    API --> DB["PostgreSQL + Drizzle"]
    API --> LLM["OpenAI-compatible integration"]
    LLM --> API
    API --> UI
    SPEC["OpenAPI contract"] --> GEN["Orval generation"]
    GEN --> C
    GEN --> Z["Zod API schemas"]
    Z --> API
```

1. The frontend creates or resumes a conversation. Its active conversation ID is stored in browser local storage.
2. The API stores visitor messages and loads the conversation history and current brief from PostgreSQL.
3. The advisor sends that context, service information and response-depth instructions to the configured model using JSON response mode.
4. The response is parsed for reply text, brief fields, suggested prompts and an optional first-message title; non-empty brief fields are saved.
5. The client updates the displayed conversation and refreshes the relevant queries.

The system prompt asks the advisor to record only established information and to direct booking enquiries to a human contact page. These are prompt instructions, not a guarantee of model behaviour. Model output can be incomplete or incorrect and should be reviewed.

## Engineering details

### Interface and interaction

The [React application](artifacts/digital-prodigy/src/App.tsx) uses Wouter routes for Discover, Solutions, Brief and Book. TanStack Query manages API state, and the [advisor context](artifacts/digital-prodigy/src/lib/advisor.tsx) manages conversation selection, response depth, pending messages and retry state. The visual system includes a canvas-based [neural core](artifacts/digital-prodigy/src/components/neural-core.tsx), ambient field and motion transitions.

### Advisor and data

The [advisor routes](artifacts/api-server/src/routes/advisor.ts) create and retrieve conversations, accept messages, read and update briefs, expose service and contact information, and return a voice-session placeholder. The [advisor implementation](artifacts/api-server/src/lib/advisor-ai.ts) assembles conversation context and parses the model's structured reply. [Drizzle schemas](lib/db/src/schema) define conversations, messages and briefs.

The source sets up an OpenAI-compatible client using a Replit integration base URL and API key. Model availability depends on the configured provider and environment.

### API contract

[OpenAPI](lib/api-spec/openapi.yaml) defines the HTTP contract; [Orval configuration](lib/api-spec/orval.config.ts) generates the React client and Zod schemas. The API validates request and response shapes using generated schemas. Date-time formats matter for the generated validation of database timestamps; see [workspace notes](replit.md).

<details>
<summary><strong>Endpoint map</strong></summary>

All routes are mounted under `/api`.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/healthz` | Health response |
| GET | `/services` | Service areas |
| GET | `/contact-options` | Human contact links |
| GET, POST | `/conversations` | List or create conversations |
| GET | `/conversations/:id` | Retrieve conversation, messages and brief |
| POST | `/conversations/:id/messages` | Submit a message and get an advisor reply |
| GET, PATCH | `/conversations/:id/brief` | Read or edit the brief |
| POST | `/voice/sessions` | Return a placeholder session descriptor |

</details>

## Source navigation

| Path | Contents |
| --- | --- |
| [artifacts/digital-prodigy](artifacts/digital-prodigy) | React, Vite, visual components and pages |
| [artifacts/api-server](artifacts/api-server) | Express application, advisor routes and model integration |
| [lib/db](lib/db) | PostgreSQL connection and Drizzle schema |
| [lib/api-spec](lib/api-spec) | OpenAPI contract and generation configuration |
| [lib/api-client-react](lib/api-client-react) | Generated React API client |
| [lib/api-zod](lib/api-zod) | Generated validation schemas |
| [lib/integrations-openai-ai-server](lib/integrations-openai-ai-server) | OpenAI-compatible server-side client and helpers |
| [replit.md](replit.md) | Existing workspace operation and design notes |

## Development

The repository is a pnpm workspace. The existing workspace notes specify Node.js 24 and PostgreSQL. The API requires `DATABASE_URL`, `PORT`, `AI_INTEGRATIONS_OPENAI_BASE_URL` and `AI_INTEGRATIONS_OPENAI_API_KEY`; the frontend Vite configuration requires `PORT` and `BASE_PATH`. Store credentials in the environment, never in the repository.

```bash
pnpm install

# Against a development database only:
pnpm --filter @workspace/db run push

# In a shell configured with the required API environment:
pnpm --filter @workspace/api-server run dev

# In a second shell configured with frontend PORT and BASE_PATH:
pnpm --filter @workspace/digital-prodigy run dev
```

The frontend requests `/api`; local or hosted deployment must route that path to the API server. The frontend and API require separate ports when run as separate processes.

```bash
pnpm run typecheck
pnpm run build
pnpm --filter @workspace/api-spec run codegen
```

The build script runs type checking before workspace builds. Code generation updates the client and validation schemas from the OpenAPI contract. See [replit.md](replit.md) for additional workspace notes and schema guidance.

## Current boundaries

- The voice session endpoint returns a descriptor; the voice console uses a simulated speech envelope. It does not establish a working real-time audio connection in the inspected source.
- The advisor does not book appointments or submit enquiries. It provides contact links.
- The inspected API routes do not show authentication or per-user conversation authorisation, and the Express app enables CORS. Protect access and review data isolation, retention, rate limiting, secret management and deployment configuration before handling real user information.
- Model-generated material requires human review. The presence of input and response validation does not establish factual accuracy or security.
- This README describes the repository snapshot; the live deployment may differ.

## Verification

The commands above are defined in the workspace scripts. This documentation was prepared by inspecting the repository's source and configuration; it does not assert that a live deployment, build, automated test suite or model evaluation was run successfully.
