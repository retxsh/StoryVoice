# StoryVoice: Phase 11: Product Performance, Evaluation & Iteration
## Why This Phase Exists

A product should evolve in response to evidence about whether it solves the intended problem, for whom, and at what cost. This phase defines how StoryVoice should be evaluated against its original objectives and records what can—and cannot—be concluded from the evidence currently available.

The key distinction is between **an evaluation system being documented** and **product performance being demonstrated**. No production analytics export, cohort data, customer interviews, support dataset, revenue report, or live reliability report was supplied for this phase. Therefore, adoption, retention, conversion, customer outcomes, and business performance cannot be reported as measured results.

### Phase 11 at a glance

```mermaid
flowchart LR
    A["Original objectives"] --> B["Collect trustworthy evidence"]
    B --> C["Evaluate outcomes and constraints"]
    C --> D["Identify gaps and failed assumptions"]
    D --> E["Prioritise changes"]
    E --> F["Update roadmap"]
    F --> G["Measure the next iteration"]
    G --> B
```

**Evaluation principle:** do not turn missing evidence into a positive or negative performance claim. Mark it unknown, establish the measurement, and make the next decision proportionate to the evidence.

## 1. Original Objectives and Evaluation Questions

StoryVoice’s product thesis is to help fiction writers turn spoken ideas into accepted, organised manuscript text through faithful transcription, controlled transformation, and writer-approved story context.

| Objective | Evaluation question |
|---|---|
| Preserve authorial control | Does the writer understand and control what becomes manuscript text? |
| Reduce friction from speech to draft | Does the workflow reduce time and effort compared with the writer’s current process? |
| Preserve source traceability | Can writers reliably connect accepted text to its source audio and transcript revision? |
| Support fiction-specific fidelity | Are names, invented terms, dialogue, voice, and narrative meaning preserved well enough? |
| Enable consistent drafting | Do writers return and accept useful text across multiple sessions? |
| Operate safely and reliably | Are failures, data loss, privacy exposure, and workflow interruption acceptably rare? |
| Sustain a viable business | Can the product deliver repeated value at a cost and price that support sustainable operation? |

These objectives are evaluation targets, not proven outcomes.

## 2. Evidence Available and Evidence Gaps

The evidence carried forward into this phase is primarily product definition, architecture and repository context, prototype assessment notes, and the documented test inventory. It is not a real-world usage dataset.

### Evidence currently available

- Product thesis, intended user, MVP scope, and North Star concept: **Weekly Accepted Draft Words**.
- A prior prototype review identified meaningful workflow risks, including accepting editor content with unsaved changes and failing to invalidate drafts after source transcript edits.
- Repository context reported test files and documented application components, but test-file presence does not establish passing tests or real-world quality.
- Prior phase work explicitly did not establish production deployment, live user adoption, paid conversion, retention, or external writer validation.

### Evidence not supplied

- Active-user and cohort data.
- Activation funnel and time-to-first-value.
- Accepted words, accepted draft rate, rejection/edit rate, or repeated drafting frequency.
- Retention by cohort or writer segment.
- Pricing experiments, paid conversion, refunds, churn, or revenue.
- Customer interviews, usability sessions, support tickets, or satisfaction measures.
- Production latency, error rate, uptime, queue health, provider cost, or incident history.
- A current roadmap with validated estimates and dependencies.

```mermaid
flowchart TD
    A["Evidence inventory"] --> B{"Is the evidence observed and attributable?"}
    B -- "Yes" --> C["Analyse with context and caveats"]
    B -- "No / not supplied" --> D["Mark unknown; define collection plan"]
    C --> E["Decision with confidence level"]
    D --> F["Measurement or research task"]
    F --> E
```

## 3. Evaluation Status

| Evaluation area | Status | What can responsibly be said |
|---|---|---|
| Product adoption | Not measured | No usage dataset supplied |
| Activation | Not measured | No onboarding or first-value funnel supplied |
| Engagement | Not measured | No session or accepted-draft activity data supplied |
| Retention | Not measured | No cohort or repeat-use data supplied |
| Conversion and revenue | Not measured | No pricing or commercial results supplied |
| User behaviour | Not validated | No observed user sessions or behavioural analytics supplied |
| Customer feedback | Not supplied | No interview, survey, or support dataset supplied |
| Technical performance | Not measured | No production telemetry or benchmark results supplied |
| Reliability | Not measured | No uptime, incident, or error-rate evidence supplied |
| Business outcomes | Not measured | No revenue, margin, acquisition, or cost evidence supplied |
| Product limitations | Partially documented | Prototype and evidence limitations are known; current production scope needs verification |
| Roadmap iteration | Proposed | Priorities below are evidence-led recommendations, not results of measured product usage |

## 4. North Star Metric: Weekly Accepted Draft Words

The North Star concept is **Weekly Accepted Draft Words (WADW)**: the number of words in manuscript text explicitly accepted by writers during a week.

This metric is closer to the product’s intended value than audio minutes, raw transcript words, or AI-generated output because it reflects writer-approved progress.

### Definition to operationalise

- Count words only when a writer explicitly accepts them into the manuscript.
- Deduplicate edits and repeated acceptance events; count the current accepted text contribution, not every event.
- Exclude raw transcripts, unaccepted candidate drafts, and deleted or superseded text according to a documented event model.
- Define week boundary, timezone, word-counting rules, and treatment of moved passages.
- Report aggregate values only where privacy and consent policy permit.
- Pair the total with active-writer count and distribution; a few high-volume writers can distort the total.

**Important:** WADW is a proposed product metric. No measured value is available in this phase.

## 5. Adoption and Activation

### Adoption

Track how many eligible writers discover, sign up for, and begin using the product. Separate acquisition source and intended user segment where the data is reliable and privacy-appropriate.

Suggested measures:

- Qualified visitors or invited writers.
- Sign-up completion rate.
- New writers starting a first project.
- First audio capture/import.
- First transcript successfully produced.

### Activation

Define activation around a meaningful first-value event, not merely account creation. A candidate activation definition is: a writer creates or opens a project, brings in speech, reviews a transcript, and accepts at least one useful manuscript passage within a defined onboarding window.

This definition must be validated with writers before it becomes a permanent KPI.

```mermaid
flowchart LR
    V["Qualified visit"] --> S["Account created"]
    S --> P["Project started"]
    P --> A["Audio captured or imported"]
    A --> T["Transcript reviewed"]
    T --> D["Draft reviewed"]
    D --> W["First passage accepted"]
```

For each step, measure completion, time-to-step, abandonment, and recoverable errors. Avoid collecting manuscript text to measure funnel progress.

## 6. Engagement and User Behaviour

Engagement should reflect useful writing activity rather than time spent in the interface.

Recommended behavioural questions:

- Do writers return to continue the same manuscript?
- Which capture path do they use: recording, audio import, or another supported path?
- Which transformation mode is selected, and how often is its output accepted?
- Where do writers edit, reject, regenerate, or abandon candidate text?
- Do writers use source comparison before accepting?
- How often do stale drafts, unsaved changes, or processing failures interrupt a session?
- Does the workflow support short capture sessions as well as longer drafting sessions?

Instrument events around workflow state transitions and errors. Do not log full audio, transcript, prompt, or manuscript content in general analytics.

## 7. Retention and Habit Formation

Retention should be measured by writer cohorts and meaningful manuscript activity. A return visit alone may not indicate value.

Candidate measures:

- Week-1, week-4, and later cohort retention.
- Share of activated writers who accept text again in a later week.
- Consecutive active writing weeks, interpreted carefully.
- Repeat use by project and by writer.
- Reasons for non-return, gathered through optional qualitative research.

Retention definitions must specify cohort entry, activity event, time window, and treatment of seasonal or episodic writing patterns. Do not label a writer “churned” without an agreed inactivity window and sufficient observation time.

## 8. Conversion and Business Outcomes

No conversion, revenue, churn, refund, or unit-economics results were supplied.

For a future commercial evaluation, connect the product funnel to:

- Trial or free-to-paid conversion, if applicable.
- Paid activation and time-to-first-value.
- Subscription renewal, cancellation, and refund.
- Revenue per active and paying writer.
- Acquisition cost by channel, with attribution caveats.
- AI/provider and infrastructure cost per accepted 1,000 words.
- Gross margin and support burden.
- Price sensitivity and reasons for purchase or non-purchase.

Pricing tiers and commercial assumptions documented in earlier work remain hypotheses until tested with actual customer behaviour.

## 9. Customer Feedback and Qualitative Research

Quantitative telemetry can show where behaviour changes; it cannot reliably explain why. Qualitative research should cover active users, new users who fail to activate, writers who stop returning, and people who decline to pay where ethically and practically feasible.

### Research plan

1. Recruit writers matching the intended user profile.
2. Observe a real writing task using the current product, not a hypothetical walkthrough alone.
3. Ask participants to narrate their existing speech-to-draft workflow.
4. Observe fidelity concerns, editing effort, trust, and acceptance decisions.
5. Ask what they would do if the product were unavailable.
6. Record themes, counterexamples, and severity without retaining manuscript content unnecessarily.
7. Distinguish observed behaviour from participant opinion and researcher interpretation.

A proposed first round is 8–12 moderated sessions, followed by targeted sessions based on unresolved questions. This is a research proposal, not completed research or a statistically representative sample.

## 10. Technical Performance and Reliability

Technical evaluation should use production or production-like evidence, with the environment and sample size stated.

| Area | Candidate measure |
|---|---|
| Web performance | Core page load and interaction latency |
| Transcription | End-to-end processing time, failure rate, and correction burden |
| Transformation | Latency, timeout rate, schema/validation failure rate |
| Background work | Queue wait, processing duration, retries, dead-letter or terminal failures |
| Data integrity | Lost, duplicated, stale, or incorrectly accepted content incidents |
| Reliability | Availability, error rate, incident count, recovery time |
| Cost | Provider and infrastructure cost per accepted 1,000 words |
| Security/privacy | Confirmed incidents, access-control findings, deletion/retention verification |

Do not define a target as achieved until telemetry and a reproducible measurement method exist. Performance targets should be set from user expectations, baseline measurements, and cost constraints.

## 11. Product Quality and Feature Effectiveness

Evaluate the complete speech-to-accepted-manuscript workflow, not isolated AI output quality.

### Core quality dimensions

- **Fidelity:** meaning, voice, dialogue, names, and invented vocabulary are preserved.
- **Control:** writers understand and choose what changes.
- **Traceability:** source audio and transcript revisions remain accessible and correctly linked.
- **Acceptance quality:** writers accept, edit, reject, or regenerate drafts for understandable reasons.
- **Workflow integrity:** unsaved edits and stale source revisions cannot silently corrupt accepted work.
- **Recoverability:** failed processing can be retried without duplicate or lost content.
- **Privacy:** sensitive manuscript material is not exposed through logs, analytics, or access-control failures.

### Evaluation method

Use consented, representative fiction-writing samples and a documented rubric. Compare outputs against the source and have writers assess usefulness. Track error categories and correction burden; do not rely on a single aggregate “AI accuracy” score.

## 12. Failed Assumptions and Risks to Re-test

The following are assumptions or risks to investigate, not confirmed failures:

- Writers may prefer speaking, but still find transcript correction too costly.
- Readable Draft may improve readability while changing voice or meaning beyond the writer’s comfort.
- A source comparison interface may be useful but add too much review friction.
- Writer-approved context may improve consistency but require burdensome setup.
- Weekly accepted words may be a useful value metric but may undercount planning, revision, and non-linear writing.
- Usage-aware pricing may align cost and value but create uncertainty or anxiety.
- Fiction-specific fidelity may be difficult to achieve consistently across accents, genres, names, and recording conditions.

For each assumption, record the evidence that would support or disconfirm it, the segment affected, and the decision it would change.

## 13. Product Limitations and Unmet Needs

Known product-development limitations carried forward include the need to verify:

- Whether source edits reliably invalidate dependent drafts.
- Whether accepting text includes the latest editor state.
- Whether audio, transcript, candidate draft, and accepted text remain distinct and recoverable.
- Whether export fidelity and file integrity are verified.
- Whether the product has real-user evidence for the intended writing workflow.
- Whether the current repository and deployment support reliable production operation.

Potential unmet needs to test—not presume—include faster correction of fiction vocabulary, transparent transformation controls, dependable long-form project organisation, continuity support that does not invent canon, and clear recovery from failed processing.

## 14. Prioritisation Framework

Use a consistent scoring approach that considers user value, evidence strength, risk reduction, effort, and strategic fit. Scores should be documented with rationale; do not imply mathematical precision where inputs are judgement-based.

Recommended priority order:

1. Protect manuscript integrity and writer control.
2. Remove activation and first-value blockers.
3. Improve fidelity and reduce correction burden.
4. Improve reliability and recoverability.
5. Validate repeat use and willingness to pay.
6. Optimise cost and scale only after value and usage patterns are understood.

## 15. Iteration Roadmap

This roadmap is a proposed sequence based on current evidence gaps and known workflow risks. It is not a roadmap derived from measured adoption or retention.

```mermaid
flowchart TD
    A["Now: establish evidence baseline"] --> B["P0: protect source and acceptance integrity"]
    B --> C["P1: validate first-value workflow with writers"]
    C --> D["P2: improve fidelity and review effort"]
    D --> E["P3: test repeat use and commercial assumptions"]
    E --> F["P4: optimise cost, performance, and scale"]
    F --> G["Reprioritise from measured results"]
```

| Priority | Workstream | Why it comes first | Evidence required to exit |
|---|---|---|---|
| P0 | Source revision, stale-draft, and unsaved-edit integrity | Protects trust and manuscript safety | Reproducible tests plus end-to-end verification of critical acceptance paths |
| P0 | Instrument privacy-safe workflow events | Without trustworthy data, product evaluation remains speculative | Event definitions, privacy review, validation, and dashboard/data quality checks |
| P1 | Observe first-value workflow with fiction writers | Tests whether the core workflow is understandable and useful | Moderated task results, friction themes, and revised activation definition |
| P1 | Measure fidelity and correction burden | Tests the core product promise | Consented sample set, rubric, writer review, and error taxonomy |
| P2 | Evaluate repeat use and retention | Determines whether value persists beyond first use | Cohort definition and sufficient observation window |
| P2 | Validate pricing and conversion | Tests business viability | Ethical pricing research or controlled commercial experiment with clear reporting |
| P3 | Cost and performance optimisation | Optimises against observed workload and value | Baselines, cost-per-accepted-word model, and target rationale |

## 16. Decision Rules

- If writers cannot reliably trust acceptance and source relationships, prioritise integrity over new features.
- If activation is low, diagnose the funnel with observed sessions before adding onboarding complexity.
- If users activate but do not return, investigate whether the product fits real writing habits and delivers repeat value.
- If writers return but accept little text, inspect fidelity, correction effort, and the definition of useful value.
- If usage is strong but cost is unsustainable, evaluate model/provider choices and workflow efficiency without degrading writer control.
- If evidence is sparse or contradictory, run the smallest useful research or measurement task before committing to a broad roadmap change.
- If a metric improves while user trust, privacy, or data integrity worsens, do not treat the metric gain as success.

## 17. Measurement and Privacy Governance

- Collect the minimum event data needed to answer a stated product question.
- Prefer workflow metadata over manuscript content.
- Document event names, definitions, ownership, retention, and access.
- Make consent and opt-out behaviour clear where required.
- Separate operational logs from product analytics.
- Redact provider payloads and user content from error logs.
- Review analytics changes for privacy and security impact.
- Do not use private manuscript content for model training or unrelated analytics without explicit, informed authorization and appropriate policy.

## 18. Reporting Cadence and Ownership

A practical cadence after real usage begins:

- **Weekly:** activation, accepted-draft activity, reliability, major user friction, and open incidents.
- **Monthly:** cohort retention, feature effectiveness, cost, feedback themes, and roadmap decisions.
- **Per release:** quality/regression results, migration outcomes, performance changes, and known limitations.
- **Quarterly or at major strategy changes:** revisit product thesis, target segment, business model, and North Star validity.

Assign a named owner to each metric and source. Every report should include date range, segment, denominator, data quality, and caveats.

## 19. Completion Record

### Completed in this phase

- Mapped StoryVoice’s original product objectives to evaluation questions.
- Distinguished available product/repository context from missing real-world evidence.
- Defined a proposed North Star metric and supporting adoption, activation, engagement, retention, commercial, quality, and reliability measures.
- Documented research methods, privacy safeguards, decision rules, and evidence requirements.
- Proposed an iteration sequence that prioritises manuscript integrity, measurement, writer validation, fidelity, and commercial learning.

### Not completed or not verified

- No product analytics, cohort analysis, customer research, pricing experiment, or business-performance analysis was performed because those datasets were not supplied.
- No production performance, uptime, reliability, or cost benchmark was measured.
- No feature-effectiveness claim is made from real-world user behaviour.
- No roadmap change was approved or applied in the repository.
- No user outcome, adoption, retention, conversion, revenue, or KPI result is claimed.

**Phase outcome:** the evaluation and iteration framework is prepared, and the next evidence-gathering priorities are defined. Product performance remains unevaluated until trustworthy real-world data is collected and analysed.

## 20. Reference Documents

Verify current versions and exact paths before linking:

- Product vision, strategy, and MVP definition.
- Product design and user-flow documentation.
- Architecture, data model, and security documentation.
- Testing and validation records.
- Deployment, monitoring, incident, and cost documentation.
- Analytics event dictionary and dashboards, once implemented.
- User research notes and consent records, once collected.
- Current product roadmap and decision log.
