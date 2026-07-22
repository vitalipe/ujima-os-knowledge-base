# Working With an LLM

The repository is designed so a maintainer can provide disorganized notes and let an LLM perform the filing and cross-linking.

## Standard intake prompt

```text
Ingest the following brain dump into the UjimaOS Knowledge Base.
Follow AGENTS.md.
Do not add facts.
Create or update the dated field note, site snapshot, findings, product implications,
and technical notes where appropriate. Update indexes.
Then list uncertainties and ask focused follow-up questions.

[PASTE NOTES HERE]
```

## Photo intake prompt

```text
Catalog these media files under the correct year and site.
Do not identify children or infer consent.
Create factual captions based only on visible content and supplied context.
Mark uncertain captions for review. Add only selected representative images to narrative pages.
```

## Correction prompt

```text
Correct the following fact in the canonical page.
Find and update dependent findings or product requirements if the correction affects them.
```

## Weekly synthesis prompt

```text
Review this week's field notes.
Identify repeated patterns, conflicting evidence, unsupported assumptions, and new questions.
Update findings only where evidence is sufficient. Keep provisional findings marked provisional.
```

## Repository maintenance rule

The LLM should prefer a small number of well-linked documents over many overlapping summaries.
