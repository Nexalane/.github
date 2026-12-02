# Nexalane documentation standard

A README is the shortest path from “what is this?” to **one verifiable result**. It is not a feature inventory. This standard governs Nexalane repository entry points, not application UI design. See the [starter patterns](../templates/readme.md) and [engineering decisions](README.md).

## First screen and structure

1. Place an original, local project banner above one text H1. State the audience, problem and distinguishing decision in plain English. Never make an image the only source of that information.
2. State maturity next to the first action. **Implemented** must point to a source file, test or reproducible result. **Design** is a reviewed or proposed contract; say which. **Concept** is an illustration, not a screenshot of a product. A draft PR is not part of the default branch. “Production” requires deployment evidence, not just a Dockerfile.
3. Offer the smallest action possible from a clean checkout: command, working input and expected output. If the project is design-only, offer a reading path or offline fixture inspection, not an imaginary installation. Identify prerequisites and the directory to run from.
4. Explain the important boundary and one failure path. Keep a diagram near the decision it explains. Link longer setup, API, operations and decision guides from the entry page; do not make empty directories to match a template. For a long README, add a short contents list or task-oriented navigation.
5. Close with supported scope, limitations, contribution/security routes and applicable licensing. For private repositories add operator responsibilities, dependencies, evidence gates and handoff, not external marketing claims.

## Visual system

- Use the approved cyan–blue–violet N on its original dark plate. Do not trace it, substitute the historical website symbol or recolor the mark. On documentation covers, use navy surfaces and the design system’s type hierarchy; reserve the bright gradient for the mark or small accents. Do not project new documentation colors onto application themes.
- Standard cover: responsive 1120 × 296 SVG, with a clear title, one short subtitle and one legible figure on a fixed dark surface. Choose a motif that explains the project (e.g. segment → resource), not decorative wiring. Export a standalone file to `docs/assets/hero.svg`; public repositories must never fetch a private asset at render time.
- Prefer standalone SVG for diagrams, PNG/WebP for real interfaces. No JavaScript, foreignObject, remote fonts, trackers or remote image dependencies in artwork. Aim for <150 KiB per cover and <500 KiB per screenshot; measure and justify exceptions.
- Use plain-text status first. Show a build/release/coverage/security badge only when the linked source actually measures that repository and branch. Do not use a planned stack as an installed-technology badge. A small table of technology → responsibility is usually more useful.
- Use descriptive alt text, selectable text equivalents, meaningful link names and sequential headings. Test the figure in light and dark GitHub themes and at narrow widths. Maintain at least 4.5:1 contrast for normal text and 3:1 for large text and meaningful graphic boundaries. Color alone may not indicate status.

## Diagrams and demonstrations

Label **current** or **proposed** above the figure. Name scope, actors, boundaries and direction; label an arrow with the data or action when ambiguous. Prefer one question per figure. Use native Mermaid for concise flows, or local accessible SVG if layout or theme behavior matters. Provide a text walkthrough. A static image is a valid fallback; do not claim a Mermaid render from source lint alone.

For screenshots, record the source revision, route, viewport, theme, synthetic fixture and reproduction steps in a guide. Crop browser chrome and identifiers without hiding errors. Check focus/contrast where relevant. Label a mockup **UI concept — not implemented** in both caption and surrounding text. Never put real patient/customer data, private endpoints, tokens or unredacted logs in a screenshot or demo.

## API and setup examples

Show request, minimal input, expected result and one useful failure. Make HTTP method, route, version, authentication assumptions and side effects explicit. Use a reserved example domain, loopback or offline fixtures; do not teach readers to send data to a live customer service. With no implemented API, use a design trace or a clearly marked contract sketch, not an executable request. Run examples against the reviewed revision when feasible and record what was not exercised. Do not introduce a dependency merely to print a sample.

## Rights and attribution

Use original artwork, owned screenshots or explicitly permitted material. Check code, documentation, examples, datasets, fonts and logos separately. A license badge describes only what the linked license covers; do not invent brand rights, add license exclusions to existing grants or change licensing during a docs pass. Preserve notices. If reuse rights are unknown, record that and ask before redistributing third-party material.

## Review protocol

Use the existing maintainer, code-review and QA steps; no new bot, webhook or parallel review loop is required.

| Change | Maintainer updates | Reviewer requests evidence of |
| --- | --- | --- |
| New repository or maturity change | README pattern, honest status, first action, real asset | Fresh checkout or design-only walkthrough, above-fold purpose and local image |
| Component, storage, integration or trust boundary | Diagram, decision link and failure path | Named nodes/arrows match the changed code or clearly labelled proposal |
| API, schema, runtime or dependency | Request/response, setup, versions and troubleshooting | Example or quickstart replay at the PR head; expected failure is safe |
| UI, route or visual change | Reproducible screenshot/caption, alt, design-system reference | Synthetic content, narrow/wide and light/dark checks; no private artifacts |
| Docs-only or renamed file | Cross-links, case, examples and asset references | Relative files exist, fragments work on GitHub, images render on the PR branch |

**Handoff record:** revision → affected claim → changed document/figure → command or manual check → result → remaining gap and review owner. If a check cannot run, say why and who can verify. Do not turn this record into new permissions, a deployment or an automatic merge.

## Scorecard

Score the old and new **README as an entry page**, in the context of its real maturity. Record evidence and outstanding gaps; the score is editorial judgment, not a certification.

| Visual quality /20 | Clarity /20 | Technical substance /20 | Developer experience /15 | Branding /15 | Completeness /10 |
| --- | --- | --- | --- | --- | --- |
| Hierarchy, meaningful figure, readable themes | Reader, problem, status, first action | Accurate boundaries, traceable example and failure behavior | Reproducible next step and discoverable deeper docs | Correct mark, consistent type, original project motif | Relevant security, limits, contribution and licensing |

Target **90/100**, not 90 at any cost. A broken quickstart, misleading status, exposed data or rights problem blocks approval regardless of score.
