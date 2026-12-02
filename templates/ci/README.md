# CI templates — inactive

Move a template into a project's workflow directory only after verified local commands, language versions, lockfiles, runner budget and least-privilege token permissions are agreed. Project-specific integration tests (e.g. Testcontainers, Playwright, provider fakes or evaluation) belong in the repository once implemented. Add an approved dependency/security check adapted to the ecosystem; do not make a remote model or clinical data a CI prerequisite. Check package license policy, signed artifacts, output consistency and supply-chain alerts. Keep deployment and publish credentials out of validation jobs. No workflows, runners, releases or deployments are activated by this directory.

- [Java](java.yml): Maven wrapper and verify; review JDK and HAPI compatibility.
- [Python](python.yml): hash-locked CI dependencies, Ruff, type check and pytest; use the repo’s locked installer where appropriate.
- [TypeScript](typescript.yml): lockfile, lint, type check, tests and build; React/Angular projects configure exact scripts.
- [.NET](dotnet.yml): SDK pinned by global.json, locked restore, build/test and default analyzers; opt-in pack validation for actual packages.

Mobile: use Android tooling on a verified CI runner, publish no signed packages from PRs, and enable native iOS builds only for a real project on authorized macOS runners. Docker: verify digest, scan/test the local image, smoke test for ARM64 and AMD64 only where dependencies support both, and keep registry publication separate. Design System has its own inactive reproducible web token validation template.
