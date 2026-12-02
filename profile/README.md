![Nexalane Technology Consulting — a request moves from capture through validation to handoff](../docs/assets/hero.svg)

# Nexalane Technology Consulting

**Vienna, Austria · Custom software, automation and system integration**

When a request moves from an inbox to a spreadsheet to a business system, someone often has to enter it twice. Nexalane starts there: map the handoff, keep the systems that work, and build the smallest useful connection between them. The goal is software that the next team can understand, operate and extend.

[Discuss a workflow](https://minh-vuong.de/nexalane/en/contact/) · [Engineering approach](https://minh-vuong.de/nexalane/en/approach/) · [Website](https://minh-vuong.de/nexalane/)

## Inside the public portfolio

Three ways to inspect the work. **Source** means there is an application to build; **design** means the inspectable artifact is a decision, specification or backlog, not a released service.

| Project | Start with a question | What you can inspect |
| --- | --- | --- |
| [HL7 FHIR Bridge](https://github.com/Nexalane/hl7-fhir-bridge) · **Design** | Which parts of an admission message belong to a patient, and which to a visit? | A bounded HL7 v2.5.1 → FHIR R4 mapping proposal, with a Java transformation core separated from a proposed Spring adapter. |
| [FHIR RAG Assistant](https://github.com/Nexalane/fhir-rag-assistant) · **Design** | When should a technical assistant decline to answer? | A local-first design for permission-checked document import, passage retrieval and citation checking. No clinical advice or hosted model. |
| [Nexalane Website](https://github.com/Nexalane/nexalane-website) · **Source** | How does one codebase serve three regional entry points? | Astro pages, TypeScript content and a static build for Austria, Germany and international visitors. |

## Engineering practice

| Discipline | A decision we make explicit |
| --- | --- |
| Enterprise software & API integration | Which system owns a record? Define the contract and exception path before connecting another service. |
| Healthcare & medical informatics | Which messages, versions and fields are in scope? Work with synthetic fixtures and publish limits rather than implying clinical validation. |
| AI engineering & retrieval | Which source supports this answer? Preserve provenance, evaluate offline and make insufficient evidence a valid outcome. |
| Process automation | What happens when an event arrives twice or cannot be processed? Keep retries, duplicates and human review visible. |
| Web, cloud & DevOps | What must a maintainer reproduce? Separate build, configuration and release; document dependencies and rollback assumptions. |

## Work with us, or explore the engineering

For project enquiries, use the [website contact page](https://minh-vuong.de/nexalane/en/contact/). For a public engineering discussion, open the relevant repository and read its status and [contribution guidance](https://github.com/Nexalane/.github/blob/main/CONTRIBUTING.md). Use fabricated examples only. Do not post patient data, customer material or credentials in an issue; see the [security policy](https://github.com/Nexalane/.github/blob/main/SECURITY.md).

[English](https://minh-vuong.de/nexalane/en/) · [Österreich](https://minh-vuong.de/nexalane/at/) · [Deutschland](https://minh-vuong.de/nexalane/de/)
