---
name: find-evidence
description: Finds published evidence for a question with real, citable papers. Use for 'what does the research say', finding sources for a claim, or building a reading list.
---

# Find evidence

1. Turn the question into 2-4 searches with different wording. Use `search_papers` with `from_year`, `type` (`review` first for an overview) and `sort: citations` for landmark work or `newest` for recent work.
2. For a quick map of a field, use `find_review_articles`. For biomedical questions add `search_pubmed`; for computing, physics or maths add `search_arxiv`.
3. Widen from the best 1-3 papers with `snowball_search` (or `get_citing_papers` / `get_references`) and `recommend_papers`.
4. Open promising papers with `get_paper` (abstract) before describing what they found. Never describe findings from a title alone.
5. Present results grouped by what they show, each with authors, year, journal and DOI. Say plainly where evidence is thin, mixed or old.
6. Run `check_retractions` on anything you recommend citing. Offer `add_to_library` to save the best papers.
