---
name: get-started
description: Introduces In-Cite and runs a first useful task. Use when the person has just connected In-Cite, asks what it can do, or is unsure where to start.
---

# Get started with In-Cite

1. Call `get_started` for the current tool list, then explain in two or three sentences what In-Cite adds: real scholarly search (250M+ works), checks before citing, citations in any style, and the person's own Library, documents and reviews.
2. Ask what they are working on (a thesis chapter, a review, a manuscript, a grant) and offer one concrete first step for it, such as `search_papers`, `check_references` or `check_claim`.
3. Searching, formatting and reference checks need no account. Tools marked "Requires an In-Cite account" start the sign-in on first use; say this before calling one.
4. If they ask about their plan, call `get_account`.

Rules for every In-Cite task:
- Cite only papers that In-Cite tools returned in this conversation. Never write a reference from memory.
- Show DOIs or links so every claim can be traced.
- AI tools use the person's monthly allowance; mention `remaining_this_month` when a result includes it.
- If a tool returns a `run_id`, wait about 30 seconds and call `get_run_result`; keep the person informed instead of starting the tool again.
