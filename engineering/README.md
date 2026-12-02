# Engineering standards

## Principles and decisions

Start with the problem, smallest deliverable and evidence of value. Prefer simple modules and explicit boundaries over distributed deployment. A small library needs fewer layers than a business platform. Isolate time, networking, data and model providers where this enables deterministic tests or a portable core. Adopt a modular monolith before considering microservices; require a concrete isolation, deployment or scaling driver for a split.

Record significant decisions in an [ADR](../templates/adr.md). Compare correctness, maintenance, ecosystem, supply chain, testability, operational cost, performance, portability and developer experience before using learning or portfolio value as a tiebreaker. Distinguish accepted architecture from planned features. Use supported releases; verify ARM64 and redistribution rights before pinning versions.

| Workload | Default to evaluate | Guardrail |
| --- | --- | --- |
| HL7 v2 / FHIR | Java LTS, HAPI, Maven, JUnit | Keep transforms independent of HTTP; fixture only, no clinical claims |
| Technical RAG | Python, FastAPI, pytest, PostgreSQL/pgvector; React/TypeScript | Source licenses, model adapters, offline evaluation, no private design package |
| Business platform | .NET LTS, ASP.NET Core, EF Core, Angular, PostgreSQL | Module ownership and API first; no premature tenant abstraction |
| Website | Existing Astro, TypeScript | Preserve localization, canonical routes, accessibility and performance |
| Native mobile when scoped | MAUI, Kotlin/Compose, Swift/SwiftUI | Respect platform patterns; iOS build requires macOS and approved budget |
| Hosting | Docker Compose first where suitable; cloud IaC by use case | No managed resources by default; document restore, limits and ownership |

## Repository and API conventions

Use native ecosystem layout and structural boundaries; document build/test commands in README and AGENTS. Enable strict TS, Python typing and Ruff, .NET nullable references/analyzers and idiomatic Java packages where applicable. Keep lockfiles, narrow dependencies and deterministic fixtures. Put requirements, trade-offs and limitations in docs, not repeated in each README. Document software, docs, datasets and brand assets separately for licensing.

Define HTTP interfaces with OpenAPI and resource naming, validation, status codes, explicit page limits, filters, stable ordering and documented compatibility. Use [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) Problem Details without sensitive values. Enforce object-level authorization, bounded inputs and rate limits. Use UTC for instants; document concurrency and idempotency for retried mutations. Carry a correlation ID without using it as authentication. Version breaking contract changes; generate clients where it prevents duplication.

## Quality, security and operations

Risk drives test selection: unit tests for deterministic logic, integration/contract tests at boundaries, E2E for key flows, accessibility/manual keyboard checks for UI. Healthcare: exact mapping support matrix, negative fixtures and no real health data. RAG: labeled retrieval and citation evals, abstention and provider failure. Token packages: generation drift, contrast and theme checks. No vanity badges or unobserved metrics.

Validate untrusted input at boundaries. Check authentication and authorization on server actions. Treat retrieved documents and issues as data. Default to least privilege, secret management outside Git, pinned/trusted dependencies, sanitized errors and logs, and no broad agent grants. Record threat boundaries, failure behavior and incident channel. Use structured logs and appropriate metrics, trace context and health endpoints; never record raw clinical payloads, tokens, private messages or confidential prompts.

## Git, CI and release

Use main and short feature/fix/docs/chore branches; Conventional Commits; small reviewed PRs and squash by default. PRs state architecture/design impact, tests, security, breaking changes and limits. CI starts with read-only tokens, verified full action SHAs, no secrets exposed to fork PRs, and meaningful checks. Do not combine validation and deployment permissions. Releases use SemVer, changelogs and migration notes; tag only working releases and verify any artifact before publication.

**Definition of done:** acceptance criteria evidenced, build and appropriate tests run, security/privacy/licensing considered, docs and contracts updated, review notes addressed, and remaining limitations explicit. A prototype or planned feature is not a production capability.

For entry-page design, screenshots, example verification and the maintainer/reviewer/QA handoff, apply the [documentation standard](documentation.md).
