![Nexalane engineering foundation: capture a request, validate it and hand it off](docs/assets/hero.svg)

# Nexalane engineering foundation

[![Stage: Documentation standard](docs/assets/status.svg)](engineering/documentation.md)

This is the source of the [public organization profile](profile/README.md), shared GitHub community files and engineering standards. It has **no application, installation step or deployment**. Read the profile for the portfolio; start here if you maintain a repository.

## Choose your route

| If you are … | First step | Output |
| --- | --- | --- |
| Starting a repository | Choose a [README pattern](templates/readme.md) and read the [documentation standard](engineering/documentation.md). | A project-specific entry point with a real first action. |
| Changing architecture or an API | Consult the [engineering guidance](engineering/README.md) and [ADR template](templates/adr.md). | An updated decision, diagram and example in the same PR as the change. |
| Reviewing a contribution | Use the [PR template](.github/PULL_REQUEST_TEMPLATE.md) and [review protocol](engineering/documentation.md#review-protocol). | Reproducible evidence, explicit gaps and a reviewer decision. |
| Reporting a problem | Read [contributing](CONTRIBUTING.md), [conduct](CODE_OF_CONDUCT.md) and [security](SECURITY.md). | An issue or private report appropriate to the data. |

## How these files reach readers

![Profile content is read by visitors; community defaults guide contributors; standards and patterns guide maintainers](docs/assets/publishing-map.svg)

GitHub reads the organization landing page from `profile/README.md` on the default branch. The root README serves this repository instead. Eligible community files are inherited only where a repository does not supply its own. Engineering guides and README patterns are **not** pushed into other repositories automatically: maintainers apply them during creation and review.

**Try it:** open [the healthcare pattern](templates/readme/healthcare.md), then compare the evidence it asks for with the [Bridge repository](https://github.com/Nexalane/hl7-fhir-bridge). No account, toolchain or patient data is required.

[Agency website](https://minh-vuong.de/nexalane/) · [Organization profile source](profile/README.md)
