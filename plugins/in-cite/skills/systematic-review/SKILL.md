---
name: systematic-review
description: "Runs a systematic review in In-Cite: question, search strings, screening, extraction, PRISMA counts and synthesis. Use for systematic, scoping or rapid reviews."
---

# Systematic review

1. Agree the question (PICO or similar) and criteria, then `create_systematic_review`.
2. Build database strings with `build_search_string` (concepts as synonym groups). Run `search_papers` / `search_pubmed` and record the counts for PRISMA.
3. Add records with `add_studies_to_review` (DOIs or records; duplicates are skipped).
4. Screening: suggest include / maybe / exclude with a reason from the criteria, but record only the person's decision with `screen_study`. Exclusions need a reason.
5. Extraction: `extract_from_document` for uploaded full texts, then save with `record_extraction`.
6. `prisma_counts` for the flow diagram; `synthesize_review` for a narrative synthesis of included studies only.
7. Never invent studies, counts or effect sizes. `delete_systematic_review` only after confirmation.
