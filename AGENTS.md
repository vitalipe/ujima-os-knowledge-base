# Instructions for AI and LLM Maintainers

This repository is expected to be maintained heavily through LLM-assisted editing. Follow these rules whenever ingesting a brain dump, meeting summary, photograph set, field visit, or technical note.

## Core rule

Do not make the author look more organized by silently making the evidence more certain than it is.

Preserve the difference between:

- **Observed:** directly seen, tested, measured, or photographed.
- **Reported:** stated by a teacher, principal, student, team member, or partner.
- **Interpretation:** the team's current explanation of the evidence.
- **Decision:** an action the team has chosen.
- **Unknown:** something that still requires investigation.

## Intake workflow

When given a field brain dump:

1. Create or update one dated field note under `ujima-fieldbook/field-notes/`.
2. Update the relevant site snapshot only with stable, confirmed facts.
3. Extract potential findings into `ujima-fieldbook/findings/`, linking each finding back to evidence.
4. Route product implications to `ujima-product/` without presenting them as field facts.
5. Route implementation details to `ujima-technical/`.
6. Update the relevant README indexes.
7. Ask focused questions about missing facts, contradictions, uncertainty, and next validation steps.

Do not duplicate the full same narrative across several files. The dated field note is the chronological evidence record. Site pages are stable summaries. Findings synthesize evidence. Product pages state implications.

## Editing rules

- Treat `CONTEXT.md` as the canonical project glossary.
- Use **UjimaOS** in prose.
- Use `ujima-os-knowledge-base` for the repository name and the shorter `ujima-*` prefix for directories inside it.
- Use ISO dates: `YYYY-MM-DD`.
- Use English only.
- Use first names by default.
- Do not publish contact information without explicit permission.
- Do not publish child names.
- Do not invent quotations.
- Mark approximate quotations as paraphrases.
- Mark incomplete inspections explicitly.
- Use `status: provisional` when evidence is incomplete.
- Use `confidence: low`, `medium`, or `high` for synthesized findings.
- Keep costs as approximate planning ranges in the unit-cost model unless a detailed bill of materials is intentionally needed.

## UjimaOS boundary

- 2023 and 2024 installations are pre-UjimaOS work.
- They may be described as projects that led to UjimaOS.
- Do not retroactively label them UjimaOS deployments.

## Media rules

- Keep media organized by year and site.
- Add every public asset to `ujima-fieldbook/media/catalog.md`.
- State when people or children are visible.
- Do not identify children in filenames or captions.
- Only publish media with appropriate permission.
- Do not apply the repository's text license to media; media remains all rights reserved unless an asset states otherwise.
- Prefer a small number of representative images in narrative pages; the catalog may contain the larger archive.
- Do not infer consent from the existence of a file.

## Standard response after an intake

An LLM should return:

1. Files created or changed.
2. Important facts extracted.
3. Provisional findings separated from direct evidence.
4. Contradictions or uncertainties.
5. A small set of targeted questions for the next intake.
