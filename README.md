# StoryVoice

**Your voice. Your story.**

StoryVoice is a voice-first manuscript drafting environment for fiction writers. It explores how writers can turn spoken ideas, rough narration, and recorded thoughts into organised, editable manuscript material without losing their intended meaning, authorial voice, or creative control.

The product concept centres on faithful transcription, controlled AI transformation, and writer-approved story context. The writer remains the authority over every meaningful change.

> **Repository status:** This repository contains product-lifecycle documentation, a standalone Phase 3 interaction prototype, and a nested Phase 4 full-stack prototype. The full-stack code and documentation describe an implementation direction, but the available project evidence does not establish that every workflow is complete, that the tests have passed, or that the application is deployed to production. See Current status and evidence boundaries.

## Contents

- Product workflow
- Core principles
- Repository map
- Choose your starting point
- Run the full-stack prototype
- Configuration and secrets
- Database migrations
- Tests and verification
- Architecture at a glance
- Security and privacy
- Limitations and non-goals
- Contributing and licensing
- Roadmap and developer resources

## Product workflow

The intended author workflow is:

1. Create or open a writing project.
2. Record a scene or import an audio file.
3. Review the source transcript.
4. Generate a separate draft using one of the transformation modes.
5. Compare and edit the draft.
6. Explicitly accept the text the writer wants to keep.
7. Organise accepted passages and export manuscript content.

The original recording, source transcript, generated drafts, and accepted manuscript passages are distinct artifacts. A generated draft is not treated as accepted manuscript text until the writer approves it.

## Core principles

- **Writer authority:** the writer decides what becomes part of the manuscript.
- **Source preservation:** transformations do not replace the original recording or source transcript.
- **Separate versions:** source material, draft revisions, and accepted passages remain distinguishable.
- **Explicit approval:** AI-generated text and inferred story context are not automatically approved.
- **Visible intervention:** transformation modes make the extent of editing explicit.

### Transformation modes

- **Faithful Transcript:** preserve the spoken wording as closely as possible.
- **Clean Transcript:** improve readability while staying close to the narration.
- **Readable Draft:** shape narration into more manuscript-like prose while retaining the writer’s intent.

## Current status and evidence boundaries

The repository contains substantial product, design, architecture, implementation, evaluation, and release documentation, plus prototype code. That is not by itself proof of a production-ready product.

The included Phase 6 and Phase 9 assessments explicitly state that runtime verification and production release readiness were not established by the evidence available to those documents. In particular, do not infer that authentication, persistent storage, real audio transcription, transformation quality, acceptance integrity, export interoperability, security, performance, or deployment have passed end-to-end verification merely because related code, tests, migrations, or specifications exist.

- **Automated tests:** commands are provided below; no passing test result is claimed by this README.
- **Provider integrations:** real provider execution and quality must be verified in the configured environment.
- **Production:** deployment is documented as pre-production / not release-authorised in the included Phase 9 assessment.
- **Product outcomes:** no measured adoption, retention, conversion, revenue, or user-outcome results are claimed.

Treat this README as a navigation and setup guide, not as a certification of implementation completeness.

## Repository map

The repository is organised around 12 product lifecycle phases. The application code is nested inside Phase 4 rather than at the repository root.

```text
StoryVoice/
├── README.md
├── Phase 1 - Problem Discovery & Research.md
├── Phase 2 - Product Strategy, Vision, Definition & Brand Identity.md
├── Phase 3 - Product Design UX:UI & Experience Architecture/
│   ├── Phase 3 - Product Design UX UI & Experience Architecture.md
│   └── StoryVoice Prototype/
│       ├── README.md
│       └── index.html
├── Phase 4 - Technical Research AI Research Data Strategy & System Architecture/
│   ├── Phase 4 -Technical Research, AI Research Data Strategy & System Architecture.md
│   └── StoryVoice - Full Stack - Prototype/
│       ├── README.md
│       ├── package.json
│       ├── src/
│       ├── supabase/migrations/
│       └── architecture and operations docs
├── Phase 5 - AI Development Engineering & Implementation.md
├── Phase 6 - Testing AI Evaluation Validation & Quality Assurance.md
├── Phase 7 - Business Model Monetisation & Commercial Strategy.md
├── Phase 8 - Go-to-Market Marketing & Distribution.md
├── Phase 9 - Deployment Production & Release Management.md
├── Phase 10 - Open Source Technical & Developer Documentation.md
├── Phase 11 - Product Performance Evaluation & Iteration.md
└── Phase 12 - Product Case Study Evaluation & Publication.md
```

## Choose your starting point

| If you want to… | Start with |
|---|---|
| Understand the problem and research | Phase 1 — Problem Discovery & Research — `Phase 1 - Problem Discovery & Research.md` |
| Understand product vision, positioning, requirements, and scope | Phase 2 — Product Strategy — `Phase 2 - Product Strategy, Vision, Definition & Brand Identity.md` |
| Explore the UX, user journeys, and interaction prototype | Phase 3 — Design and Experience — `Phase 3 - Product Design UX:UI & Experience Architecture/` |
| Understand the technical research and target architecture | Phase 4 — Technical Research and Architecture — `Phase 4 - Technical Research AI Research Data Strategy & System Architecture/` |
| Inspect the full-stack prototype | Full-stack prototype README — `Phase 4 - Technical Research AI Research Data Strategy & System Architecture/StoryVoice - Full Stack - Prototype/README.md` |
| Find the code, migrations, and architecture references | Full-stack prototype directory — `Phase 4 - Technical Research AI Research Data Strategy & System Architecture/StoryVoice - Full Stack - Prototype/` |
| Follow engineering implementation decisions | Phase 5 — Engineering and Implementation — `Phase 5 - AI Development Engineering & Implementation.md` |
| Understand test strategy and verification gaps | Phase 6 — Testing and Validation — `Phase 6 - Testing AI Evaluation Validation & Quality Assurance.md` |
| Review business and monetisation assumptions | Phase 7 — Business Model — `Phase 7 - Business Model Monetisation & Commercial Strategy.md` |
| Review marketing, distribution, and launch strategy | Phase 8 — Go-to-Market — `Phase 8 - Go-to-Market Marketing & Distribution.md` |
| Review deployment gates and operations | Phase 9 — Deployment and Release — `Phase 9 - Deployment Production & Release Management.md` |
| Find developer documentation and publication requirements | Phase 10 — Developer Documentation — `Phase 10 - Open Source Technical & Developer Documentation.md` |
| Review product metrics and evidence gaps | Phase 11 — Performance Evaluation — `Phase 11 - Product Performance Evaluation & Iteration.md` |
| Read the case study and publication assessment | Phase 12 — Case Study and Publication — `Phase 12 - Product Case Study Evaluation & Publication.md` |

## Run the full-stack prototype

The full-stack application lives in:

`Phase 4 - Technical Research AI Research Data Strategy & System Architecture/StoryVoice - Full Stack - Prototype/`

Run commands from that directory, not from the repository root.

### Prerequisites

- Node.js 20+ LTS or Node.js 22
- npm 10+
- A Supabase project for configured authentication, database, and storage workflows
- Provider credentials for real speech-to-text and AI transformation calls; mock adapters may be available for development flows

### Install and start

```bash
cd "Phase 4 - Technical Research AI Research Data Strategy & System Architecture/StoryVoice - Full Stack - Prototype"

npm install
cp .env.example .env.local
```

Edit `.env.local` with the values for your environment, then run the development server:

```bash
npm run dev
```

Open http://localhost:3000.

Run the background worker in a second terminal, from the same prototype directory:

```bash
npm run worker
```

### Available package scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the Next.js application |
| `npm run start` | Start the built application |
| `npm test` | Run the Vitest test suite once |
| `npm run test:watch` | Run Vitest in watch mode |
| `npm run worker` | Start the background worker |

The `package.json` also defines `npm run lint`; confirm compatibility with the installed Next.js version before relying on it.

## Configuration and secrets

The prototype’s `.env.example` lists these configuration keys:

| Variable | Purpose |
|---|---|
| `NODE_ENV` | Runtime environment |
| `NEXT_PUBLIC_APP_URL` | Application base URL |
| `LOG_LEVEL` | Logging level |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase public/anonymous key |
| `SUPABASE_SERVICE_ROLE_KEY` | Privileged Supabase server key |
| `DATABASE_URL` | PostgreSQL connection string |
| `DEEPGRAM_API_KEY` | Deepgram speech-to-text provider |
| `OPENAI_API_KEY` | OpenAI provider configuration |
| `GEMINI_API_KEY` | Gemini transformation provider |
| `ANTHROPIC_API_KEY` | Anthropic transformation provider |
| `STORAGE_AUDIO_BUCKET` | Audio storage bucket name |
| `STORAGE_EXPORTS_BUCKET` | Export storage bucket name |
| `WORKER_CONCURRENCY` | Worker concurrency |
| `WORKER_POLL_INTERVAL_MS` | Worker polling interval |
| `WORKER_LEASE_SECONDS` | Worker lease duration |

Use `.env.example` as the source of truth for placeholder values. Never commit `.env.local`, real API keys, service-role credentials, database passwords, signed URLs, or private manuscript/audio data. Keep privileged keys server-side only. Do not expose secrets through `NEXT_PUBLIC_` variables.

## Database migrations

The prototype includes Supabase SQL migrations under:

`supabase/migrations/`

The included files are:

- `20261122000001_initial_schema.sql`
- `20261122000002_queue_helpers.sql`

Review the migration contents and target environment before applying them. Use an isolated development database first; do not run migrations against a production database without a backup and an explicit migration/recovery plan. The presence of migration files does not confirm that a live database has been migrated or matches the repository schema.

## Tests and verification

From the full-stack prototype directory:

```bash
npm test
npm run test:watch
```

The repository includes unit and integration test source files, with a test strategy documented in `TESTING.md`. The included Phase 6 assessment reports that test execution, real provider quality, end-to-end persistence, security checks, performance, and several other runtime behaviours were **not verified** in the evidence available to that assessment.

Record the command, environment, date, and exit status when you run tests. Do not describe tests as passing unless you have run them successfully in the current checkout.

## Architecture at a glance

The full-stack prototype is described as a modular monolith using Next.js App Router, React, TypeScript, Supabase/PostgreSQL, private object storage, and an asynchronous worker.

```mermaid
flowchart LR
    A["Writer / browser"] --> B["Next.js application"]
    B --> C["Supabase Auth + PostgreSQL"]
    B --> D["Private object storage"]
    B --> E["Durable job queue"]
    E --> F["Background worker"]
    F --> G["Speech-to-text provider"]
    F --> H["AI transformation provider"]
    F --> C
    F --> D
    B --> I["Writer reviews, edits, and accepts"]
```

This is a conceptual view of the documented design, not a verified production topology. See the prototype’s `ARCHITECTURE.md`, `SYSTEM_DESIGN.md`, `DATA_MODEL.md`, `AI_ARCHITECTURE.md`, and `API_SPECIFICATION.md` for more detail.

## Security and privacy

StoryVoice is intended to handle private creative work. Before using real manuscripts or recordings, review:

- Security architecture and threat model — `Phase 4 - Technical Research AI Research Data Strategy & System Architecture/StoryVoice - Full Stack - Prototype/SECURITY.md`
- Privacy and data retention — `Phase 4 - Technical Research AI Research Data Strategy & System Architecture/StoryVoice - Full Stack - Prototype/PRIVACY_AND_DATA_RETENTION.md`
- Deployment and operations — `Phase 4 - Technical Research AI Research Data Strategy & System Architecture/StoryVoice - Full Stack - Prototype/DEPLOYMENT.md`

The documentation describes intended controls; it does not establish that a security audit, privacy review, deletion test, backup restoration, or production operational check has passed. Use synthetic or non-sensitive content until the relevant controls have been verified.

## Limitations and non-goals

- StoryVoice is a drafting aid, not an autonomous author. The writer retains editorial authority.
- AI output can be inaccurate or alter meaning; review and approval are essential.
- The repository does not establish production availability, production-scale reliability, or validated product-market fit.
- Product concepts, architecture plans, code presence, test definitions, and verified runtime behaviour are different evidence categories.
- The current documentation does not claim measured adoption, retention, revenue, or user outcomes.

## Contributing and licensing

Contributions should begin with the relevant phase document and the full-stack prototype’s architecture and testing references. Keep changes scoped, preserve source/draft/accepted-content boundaries, and document meaningful technical decisions.

No license file was found in the supplied repository archive. Until a license is added and its terms are confirmed, do not assume the code or documentation is licensed for reuse, redistribution, or commercial use. Contribution and security-reporting processes should be confirmed by the maintainers before opening a public contribution or disclosing a vulnerability.

## Roadmap and developer resources

The lifecycle roadmap is documented across Phases 1–12. For implementation work, start with Phase 5 and the full-stack prototype. For readiness, verification, and release boundaries, read Phases 6 and 9 before treating a workflow as complete or production-ready.

Key technical references inside the full-stack prototype:

- `ARCHITECTURE.md` — system topology and architectural principles
- `SYSTEM_DESIGN.md` — subsystem responsibilities and flows
- `DATA_MODEL.md` — database entities and relationships
- `API_SPECIFICATION.md` — documented API contracts
- `AI_ARCHITECTURE.md` — transcription and transformation design
- `SECURITY.md` — security model and threat considerations
- `PRIVACY_AND_DATA_RETENTION.md` — data lifecycle and retention
- `ENVIRONMENT_SETUP.md` — local environment setup
- `TESTING.md` — test strategy
- `DEPLOYMENT.md` — deployment and operations
- `ADR/` — architecture decision records

**Follow the journey on Twitter/X:** @retxsh — https://x.com/retxsh
