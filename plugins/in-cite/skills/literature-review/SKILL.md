---
name: literature-review
description: Writes a literature review from papers the person chooses. Use when they have a set of papers and want them synthesised into a review section.
---

# Literature review

1. Gather 3-30 papers (DOIs or ids), from the Library, `search_papers` or `snowball_search`. Confirm the list with the person.
2. Call `literature_review` with the ids and an optional `focus`. The papers are saved to their Library first. If a `run_id` comes back, poll `get_run_result`.
3. The review draws only on those papers. Offer `format_references` for the reference list and `check_claim` for key sentences.
4. For a broader question without chosen papers, use `deep-research` instead.
