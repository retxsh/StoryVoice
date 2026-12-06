# StoryVoice: Phase 10: Open Source, Technical & Developer Documentation
## Why This Phase Exists

A product is not independently maintainable merely because its code is available. Developers need to understand what it does, how its parts fit together, how to run it safely, where its configuration comes from, and which behaviours are intentional versus incomplete.

This phase establishes a documentation baseline for StoryVoice. It is written to help a new developer orient themselves, set up a local environment, understand the system boundaries, find relevant code, and contribute without treating assumptions as confirmed implementation details.

**Evidence boundary:** the repository context available for this phase identifies a nested full-stack application using Next.js 15.1.7, React 19, TypeScript, Supabase, and Vitest, with application routes/API handlers, services, components, tests, a worker, migrations, architecture records, and operational documentation. The actual repository was not modified or re-audited as part of this document generation. Consequently, repository-specific commands, environment-variable names, endpoint contracts, license status, and implementation details must be confirmed against the current checkout before this document is published as canonical project documentation.

### Phase 10 at a glance

```mermaid
flowchart LR
    A["Understand the product"] --> B["Set up a safe local environment"]
    B --> C["Trace the architecture and code"]
    C --> D["Run, test, and debug"]
    D --> E["Make a scoped change"]
    E --> F["Document, review, and release"]
```

**Completion standard:** a coherent developer documentation set exists, with unknowns clearly marked and publication gates defined. This document does not claim that the repository has been updated, licensed, or independently validated by an external contributor.

## 1. Product Overview

StoryVoice is a voice-first manuscript drafting environment for fiction writers. It helps writers turn spoken ideas into accepted, organised manuscript text while keeping the writer in control of what becomes part of the manuscript.

The product separates the source audio, transcript, transformed draft, and accepted manuscript text. A generated or inferred suggestion is not canonical story fact unless the writer approves it.

### Core product principles

- **Writer authority:** the writer decides what is accepted into the manuscript.
- **Source traceability:** drafts should remain connected to the source material and transcript revision from which they were created.
- **Reversible transformation:** a transformation should not silently overwrite the original source.
- **Explicit acceptance:** generated or transformed text remains a candidate until accepted.
- **Fiction-aware fidelity:** names, invented terms, dialogue, voice, and narrative meaning matter.
- **Privacy by design:** manuscript content and audio are private user material.

### Primary user and success measure

The primary user is an active independent fiction writer. The product’s North Star concept is **Weekly Accepted Draft Words**: manuscript words the writer explicitly accepts, not raw transcript volume or unreviewed AI output.

## 2. Problem Statement and Product Boundaries

Writers may capture ideas by speaking, but turning those recordings into usable manuscript text can require transcription, cleanup, restructuring, and careful review. General-purpose transcription and writing tools may not preserve a clear relationship between source audio, transcript, transformed draft, and accepted manuscript.

StoryVoice’s product hypothesis is that a fiction-specific, writer-controlled workflow can reduce that friction without taking authorship away from the writer.

This is a product hypothesis, not proof of market demand or user outcomes. The available research summary does not establish validated conversion, retention, or willingness to pay.

### In scope for the product concept

- Audio capture or import.
- Transcription and fiction vocabulary support.
- Controlled transformation modes: Faithful Transcript, Clean Transcript, and Readable Draft.
- Source comparison and draft editing.
- Writer approval of manuscript text.
- Scene organisation and limited, writer-approved story context.
- Export of accepted manuscript content.
- Usage, privacy, and data-integrity controls.

### Out of scope unless separately approved

- Treating model inference as authoritative story canon.
- Silently overwriting source recordings or accepted manuscript text.
- Publishing private manuscript content into analytics or logs.
- Claiming guaranteed transcription accuracy, publication quality, or commercial outcomes.

## 3. Repository Orientation

The repository context previously reviewed identified the application under:

```text
Phase 4 - Technical Research AI Research Data Strategy & System Architecture/
└── StoryVoice - Full Stack - Prototype/
```

The nested application was reported to contain:

```text
StoryVoice - Full Stack - Prototype/
├── src/
│   ├── app/          # App routes and API handlers
│   ├── components/   # UI components
│   ├── services/     # Application/service logic
│   ├── lib/          # Shared utilities and infrastructure
│   └── worker/       # Background-worker code
├── tests/            # Automated tests
├── supabase/         # Database migrations and related configuration
├── docs/             # Architecture, API, security, operations, and other docs
├── package.json
└── ...
```

This is an orientation map, not a guaranteed exhaustive or current file tree. Confirm names and responsibilities in the active checkout before copying it into the repository README.

### Suggested first-read order

1. This README / product overview.
2. Architecture and data model.
3. Local setup and environment configuration.
4. API reference and background-worker flow.
5. Testing and known limitations.
6. Contribution guidelines and release process.

## 4. Architecture Overview

The application has been described as a modular full-stack application with a separate background worker. The architecture documentation should preserve the key data-integrity rule: source audio, transcript revisions, candidate drafts, and accepted manuscript text are distinct records with explicit relationships.

```mermaid
flowchart TD
    WR["Writer"] --> UI["Web application"]
    UI --> API["Application routes / API handlers"]
    API --> DB[("Database<br/>projects, revisions, approvals")]
    API --> STORE[("Private object storage<br/>audio and exports")]
    API --> JOB["Durable background job"]
    JOB --> WORKER["Background worker"]
    WORKER --> STT["Speech-to-text provider"]
    WORKER --> LLM["Transformation provider"]
    STT --> WORKER
    LLM --> WORKER
    WORKER --> DB
    DB --> UI
    UI -->|Review and explicit acceptance| DB
```

**Diagram status:** conceptual architecture based on the previously reviewed repository/architecture context. It must be checked against the current code and deployed configuration before being presented as an exact runtime topology.

### Architecture invariants

- A draft is tied to the exact transcript revision used to produce it.
- A changed source transcript makes dependent drafts stale or otherwise requires an explicit resolution.
- Acceptance is an explicit writer action and must not silently discard unsaved edits.
- Original audio is preserved separately from derived text.
- Provider calls and background work are observable without logging manuscript content unnecessarily.
- Authentication and authorization are enforced at the server/data boundary, not only in the interface.

## 5. Technology and Dependencies

The repository context previously identified these technologies:

| Area | Previously identified | Documentation requirement |
|---|---|---|
| Web framework | Next.js 15.1.7 | Confirm installed version in the lockfile |
| UI library | React 19 | Confirm installed version in the lockfile |
| Language | TypeScript | Document compiler and lint settings from repository config |
| Data/auth | Supabase | Document local and hosted setup, policies, and migrations |
| Tests | Vitest | Document exact test commands and environment needs |
| Background processing | Worker code present | Document worker entrypoint, queue semantics, and shutdown behaviour |

Versions and choices are historical repository observations, not a substitute for checking the current manifest and lockfile.

## 6. Local Installation and Setup

### 6.1 Prerequisites

Before setup instructions are published, confirm the supported Node.js version and package manager from repository configuration. The setup guide should name:

- Supported Node.js version or range.
- Package manager and lockfile.
- Required local services, such as Supabase or a compatible local backend.
- Required provider credentials for optional AI workflows.
- Operating systems actually exercised by the team.

Do not invent a minimum version or imply cross-platform validation without evidence.

### 6.2 Initial checkout

```bash
git clone <repository-url>
cd <repository-directory>
```

Then use the package manager that matches the committed lockfile. Do not mix package managers or regenerate the lockfile unintentionally.

### 6.3 Install dependencies and configure the environment

The exact package-install command and environment-variable names must be copied from the current repository’s package manager files, environment example, and configuration validation code. The published guide should not ask developers to guess secrets or copy production credentials into local development.

Recommended configuration workflow:

1. Copy the checked-in example environment file to the documented local-only filename.
2. Fill only the values required for the chosen development mode.
3. Keep provider credentials and service-role keys server-side.
4. Confirm local data and storage are isolated from production.
5. Start the required local services.
6. Run migrations against the intended local database.
7. Start the web application and, where needed, the background worker in separate terminals.

```mermaid
flowchart TD
    A["Clone repository"] --> B["Install with lockfile package manager"]
    B --> C["Create local environment file"]
    C --> D["Start local dependencies"]
    D --> E["Apply migrations to local database"]
    E --> F["Run web app and worker"]
    F --> G["Run health checks and tests"]
```

### 6.4 Known package scripts

The previously reviewed package metadata reported these scripts:

| Script | Reported purpose |
|---|---|
| `dev` | Start the development application |
| `build` | Build the application |
| `start` | Start the built application |
| `lint` | Run linting |
| `test` | Run tests |
| `worker` | Start the background worker |

Confirm exact script definitions and any required environment before publishing runnable commands. The script names above are not evidence that each command currently succeeds.

## 7. Environment Configuration and Secret Handling

The exact variable names and required/optional status are not established in the available repository summary. The canonical environment reference must be generated from the current `.env.example`, schema/validation code, deployment configuration, and provider setup—not from guessed names.

For every variable, document:

| Field | What to record |
|---|---|
| Name | Exact key as used in code |
| Purpose | What behaviour it configures |
| Required when | Local, test, worker, staging, or production |
| Example | Safe placeholder only; never a real secret |
| Secret? | Whether it must remain server-side |
| Owner/provider | Where it is issued and rotated |
| Failure mode | What breaks when absent or invalid |

### Security rules

- Never commit API keys, access tokens, database passwords, service-role keys, or production credentials.
- Never expose privileged credentials through browser-visible variables.
- Use separate credentials and data for development, test, staging, and production.
- Rotate any secret that is accidentally committed or exposed.
- Keep manuscript text, audio, and personally identifying information out of ordinary logs and issue reports.

## 8. Database, Migrations, and Data Model

The repository context reported two Supabase SQL migrations. The exact migration names, schema, constraints, row-level security policies, and current applied state must be checked against the migration files and target database.

The data model documentation should explicitly describe:

- User and project ownership.
- Original audio objects and their metadata.
- Transcript revisions and source relationships.
- Candidate drafts and the transcript revision they derive from.
- Accepted manuscript passages and acceptance history.
- Background jobs, retries, and terminal failure states.
- Export generation and access control.
- Deletion, retention, and recovery behaviour.

### Migration safety

- Review migrations before applying them.
- Test against a disposable local database first.
- Prefer backward-compatible changes when application and worker versions may overlap.
- Document required backfills and rollback or forward-recovery strategy.
- Never describe a migration as production-applied unless the target environment confirms it.

## 9. API Documentation

The exact endpoint inventory and request/response schemas are not available in the current phase context. Therefore, this document does **not** invent route names, HTTP methods, payloads, status codes, or authentication requirements.

The canonical API reference should be generated from the actual route handlers and validated schemas. For every endpoint, record:

- Method and path.
- Purpose and caller.
- Authentication and ownership checks.
- Request schema and validation errors.
- Success response schema.
- Error codes and retry guidance.
- Idempotency and concurrency behaviour.
- Rate/usage limits, if implemented.
- Side effects, jobs enqueued, and data created.
- Whether manuscript content can appear in the response or logs.

### API contract review checklist

```mermaid
flowchart LR
    A["Inspect route handler"] --> B["Identify input and output schemas"]
    B --> C["Trace auth, ownership, and side effects"]
    C --> D["Add examples and error cases"]
    D --> E["Verify against tests"]
    E --> F["Publish versioned API reference"]
```

API documentation must describe observed implementation, not intended behaviour alone.

## 10. Background Worker and AI Provider Flow

The repository context indicates worker code and AI-related service documentation. Exact queue implementation, provider adapters, model identifiers, retry policies, and timeout values require current-code verification.

The developer guide should explain:

1. Which application action creates a job.
2. How the job is persisted and claimed.
3. How duplicate delivery is handled.
4. Which provider adapter is invoked and how configuration is selected.
5. How transient and permanent failures are distinguished.
6. How progress and final results are stored.
7. How a writer can retry, cancel, or recover from failure.
8. How worker shutdown and deployment overlap are handled.

Provider names and model identifiers should be treated as configuration and versioned dependencies. Reconfirm them before release; do not assume an older architecture note remains current.

## 11. Code Structure and Change Boundaries

Use the current source tree as the authority for exact paths. The previously reported high-level layout suggests these responsibilities:

- `src/app`: route composition and API entrypoints.
- `src/components`: presentation components.
- `src/services`: application workflows and domain operations.
- `src/lib`: shared infrastructure and utilities.
- `src/worker`: asynchronous processing.
- `tests`: automated checks.
- `supabase`: migrations and database-related assets.
- `docs`: technical and operational references.

### Change-boundary guidance

- Keep UI presentation separate from domain rules.
- Keep provider-specific logic behind service/adapter boundaries where the codebase supports it.
- Enforce ownership and data-integrity rules on the server.
- Avoid coupling manuscript acceptance to transient UI state.
- Add or update tests when changing transformation, revision, acceptance, export, or authorization behaviour.
- Update docs when changing setup, configuration, API contracts, migrations, worker behaviour, or operational procedures.

## 12. Usage Examples

These examples describe intended developer workflows. They are not proof that every command or workflow has been verified in the current checkout.

### Run the application

```bash
# Use the package manager and environment setup documented by the repository.
# Confirm exact script definitions in package.json before publishing.
<package-manager> run dev
```

### Run tests and lint

```bash
<package-manager> run test
<package-manager> run lint
```

### Build and start

```bash
<package-manager> run build
<package-manager> run start
```

### Run the worker

```bash
<package-manager> run worker
```

Replace `<package-manager>` with the one specified by the committed lockfile. The commands should be tested from a clean checkout before this section is marked verified.

## 13. Testing and Quality Checks

The repository context reported eight test files and Vitest. Test-file presence alone does not establish passing tests or complete coverage.

The developer documentation should separate:

- Unit tests for domain rules and utilities.
- Integration tests for service, database, provider, and export boundaries.
- UI/component tests, if present.
- End-to-end tests against a running application.
- Manual verification of audio capture, transcription, transformation, acceptance, and export.
- Security and data-integrity checks.

### Minimum change verification

```mermaid
flowchart TD
    A["Make a scoped change"] --> B["Run targeted tests"]
    B --> C["Run full test suite"]
    C --> D["Run lint and type checks"]
    D --> E["Build application"]
    E --> F["Verify affected workflow manually or in E2E"]
    F --> G["Review privacy and data-integrity impact"]
    G --> H["Update docs and release notes"]
```

Record actual commands, results, environment, and known failures. Do not report a test as passed based only on the presence of a test file.

## 14. Troubleshooting

This section gives safe first checks. Error-specific fixes should be added only after confirming the actual error and current setup.

| Symptom | First checks |
|---|---|
| Dependency install fails | Confirm Node.js/package-manager version and use the committed lockfile |
| App cannot start | Check required environment keys, port conflicts, and startup logs |
| Database connection fails | Confirm local service status, URL/credentials, and migration target |
| Authentication fails | Check local auth configuration and redirect/callback settings |
| Worker does not process jobs | Confirm worker is running, queue configuration matches, and job state is inspectable |
| AI operation fails | Check provider configuration, quota, timeout, request validation, and provider status |
| Export is missing or invalid | Check job completion, object permissions, content type, and export logs without exposing manuscript text |
| Tests fail locally | Confirm test environment setup, database fixtures, and whether external services are mocked |
| Build fails | Read the first compiler error; confirm generated types and environment assumptions |

When reporting a defect, include the reproducible steps, expected and actual behaviour, relevant version/commit, sanitized logs, and whether the issue affects private manuscript data. Never attach real user manuscripts or secrets unless a secure, approved process explicitly requires them.

## 15. Known Limitations and Unverified Areas

The following are documentation and validation limits, not necessarily confirmed product defects:

- Current repository state was not re-opened during preparation of this phase document.
- The exact endpoint inventory and schemas have not been independently verified.
- Exact environment variable names and setup dependencies have not been verified.
- Current license and third-party license obligations have not been verified.
- External-contributor setup and contribution flow have not been tested.
- CI configuration was not detected in the previously reviewed tree; recheck the current branch.
- No claim is made that the current test suite passes, a clean install succeeds, or a production build is reproducible.
- No claim is made that the product is safe for real user manuscripts or production use solely because documentation exists.

## 16. Licensing and Open-Source Readiness

The previously reviewed repository metadata indicated no license file. Confirm this against the current repository before publication.

**Do not describe StoryVoice as open source until a license is deliberately selected, approved, and included in the repository.** Public source availability without a license does not provide contributors with clear reuse permissions.

Before selecting a license:

1. Confirm who owns the code and has authority to license it.
2. Review dependencies, generated assets, fonts, model/provider SDKs, and copied snippets.
3. Decide whether the intended project is open source, source-available, or private.
4. Obtain any required legal or organizational approval.
5. Add the chosen license text and copyright notices.
6. Add third-party notices and dependency attribution where required.
7. State contribution terms and whether contributor sign-off is required.
8. Ensure the README’s license statement matches the actual repository files.

No license is selected by this phase document.

## 17. Contribution Guidelines

The contribution guide should be added to the repository only after maintainers confirm the project’s contribution policy and review capacity.

### Proposed contributor workflow

1. Read the product overview, architecture, setup, and known limitations.
2. Check existing issues and discussion before starting substantial work.
3. Create a focused branch and keep changes scoped.
4. Add tests for behaviour changes and update documentation.
5. Run the checks required by the repository.
6. Open a pull request with context, implementation notes, test evidence, and risks.
7. Respond to review and maintainers’ requests.
8. Do not merge or release without the required approvals.

### Pull request checklist

- [ ] The problem and intended behaviour are clear.
- [ ] Scope is focused and user-visible behaviour is described.
- [ ] Tests and quality checks are listed with actual results.
- [ ] Database/API/configuration changes are documented.
- [ ] Privacy, authorization, and data-integrity impacts are considered.
- [ ] No secrets or private manuscript content are included.
- [ ] Known limitations and follow-up work are disclosed.

## 18. Security and Responsible Disclosure

The security policy must provide a verified contact or reporting channel before publication. Do not invent an email address or promise a response time that maintainers have not agreed to.

Until a private reporting channel is established, avoid asking reporters to post exploitable details, credentials, or private manuscript data in public issues. Document supported versions, scope, and the process for coordinating a fix once maintainers approve it.

## 19. Release Notes and Versioning

Release notes should describe shipped changes, not planned work. Use the project’s adopted versioning convention; if none exists, choose and document one before the first public release.

Each release entry should include:

- Version and date.
- User-visible changes.
- API, database, configuration, or worker compatibility changes.
- Migration and deployment notes.
- Security fixes, without exposing exploit details.
- Known issues and workarounds.
- Verification evidence and supported upgrade path.

No release history is asserted by this document. Add release notes from actual tags and merged changes.

## 20. Developer Resources

Maintain a short, current index linking to the canonical source for each topic:

| Resource | Canonical source to maintain |
|---|---|
| Product overview | Repository README |
| Architecture and decisions | Architecture docs and ADRs |
| Data model and migrations | Schema docs and migration files |
| API reference | Route handlers and validated API documentation |
| Local setup | Setup guide and environment example |
| Testing | Test configuration and testing guide |
| Security | Security policy and security documentation |
| Operations | Deployment, monitoring, backup, and incident runbooks |
| Release history | Repository releases and changelog |
| Contribution policy | `CONTRIBUTING.md` |
| License and third-party notices | `LICENSE` and notices file |

Keep one canonical source per subject and link to it from the README. Avoid duplicating contradictory setup instructions across multiple documents.

## 21. Documentation Maintenance

Documentation is part of the product’s change surface.

- Assign an owner for README, setup, architecture, API, security, and operations docs.
- Review documentation whenever code, configuration, migrations, or deployment behaviour changes.
- Prefer examples that are executable and tested.
- Mark conceptual diagrams and unverified assumptions clearly.
- Remove obsolete instructions instead of leaving competing versions.
- Review links, commands, environment keys, and API examples during release preparation.
- Keep internal-only operational details out of public docs when they would expose secrets or create security risk.

## 22. Documentation Publication Checklist

The following gates must be completed before this package is treated as canonical repository documentation:

- [ ] Re-open the current repository and confirm the default branch and application path.
- [ ] Confirm the exact package manager, Node.js support range, and package scripts.
- [ ] Verify clean-checkout install, environment setup, migration, app startup, and worker startup.
- [ ] Generate the exact environment-variable reference from code and example files.
- [ ] Inventory API routes and validate examples against schemas and tests.
- [ ] Reconcile architecture diagrams with current code and deployed topology.
- [ ] Verify test commands and record actual results.
- [ ] Confirm license choice, ownership, dependency notices, and contribution terms.
- [ ] Confirm security-reporting contact and contribution review process.
- [ ] Add or reconcile README, setup, API, contribution, license, changelog, and troubleshooting files in the repository.
- [ ] Have a developer unfamiliar with the codebase follow the guide from a clean environment and record friction.
- [ ] Obtain maintainer approval and publish the documentation with a versioned release or commit.

## 23. Completion Record

### Completed in this phase

- Prepared a structured developer-documentation baseline covering product overview, problem statement, repository orientation, architecture, stack, setup, configuration, data model, API documentation requirements, worker flow, code boundaries, usage examples, testing, troubleshooting, limitations, licensing, contributions, security reporting, release notes, resources, and maintenance.
- Added diagrams for the developer journey, conceptual system architecture, local setup, API documentation workflow, and quality-check workflow.
- Explicitly separated repository facts previously reported from items requiring fresh verification.
- Defined publication gates for converting this baseline into canonical repository documentation.

### Not completed or not verified

- No files were committed to or edited in the Git repository.
- No clean-checkout installation, build, test run, API audit, or external-contributor usability test was performed.
- No license was selected or added.
- No actual endpoint list, environment-variable list, or release history was asserted without source verification.
- No open-source publication or release was performed.

**Phase outcome:** the documentation baseline is prepared. Open-source readiness and independently reproducible setup remain unverified until the publication checklist is completed against the current repository.

## 24. Reference Documents

Use the current repository as the source of truth for these materials; verify exact paths and current contents before publishing links:

- `README.md`
- Architecture documentation and Architecture Decision Records (ADRs)
- Data model and Supabase migration files
- API specification and actual route handlers
- Environment example and configuration validation
- Security and privacy documentation
- Testing guide and test configuration
- Deployment, operations, backup, and incident documentation
- `CONTRIBUTING.md`
- `LICENSE` and third-party notices
- Changelog or repository release history
