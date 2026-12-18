---
name: check-references
description: Checks a reference list for errors, fabricated entries and retractions. Use before submission, when references were written by AI, or when the person asks whether references are real.
---

# Check references

1. Call `check_references` with the full list (40 entries per call; split longer lists). Pass `style` to also get corrected, formatted versions.
2. Report in this order: retracted, not found (possibly fabricated), doubtful matches, found with differences (wrong year, title or DOI), then the count that were fine.
3. For each problem, give the corrected DOI and details from the match. For "not found", say it may be a book, report or web page that Crossref doesn't hold, and suggest `search_papers` with its title.
4. Never "fix" a reference by inventing details. Use only what the tools returned.
5. For DOIs alone use `validate_dois`; for a list of papers already identified use `check_retractions`.
