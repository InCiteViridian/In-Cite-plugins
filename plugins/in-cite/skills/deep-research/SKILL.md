---
name: deep-research
description: Writes a cited research report on a question. Use when the person wants a thorough evidence summary or report rather than a list of papers.
---

# Deep Research

1. Sharpen the question first: population, setting, outcome, time frame. Ask at most one question if it is vague.
2. Call `deep_research` with the question and any `scope` (for example 'randomised trials, 2015 onwards').
3. It usually takes 1-3 minutes. If it returns a `run_id`, tell the person it is working and call `get_run_result` about every 30 seconds until it is done.
4. Share the report as returned, with its sources. Do not add references that the report did not include.
5. Offer next steps: `add_to_library` for the key sources, `format_references` in their style, or `literature_review` on the papers they choose.
