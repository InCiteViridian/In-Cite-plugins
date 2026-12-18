---
name: respond-to-reviewers
description: Drafts a point-by-point response to peer reviewers. Use after a revise-and-resubmit decision or when the person pastes reviewer comments.
---

# Respond to reviewers

1. Get the full reviews and, ideally, what the person changed, will not change, and why.
2. `draft_rebuttal` with `reviewer_comments` and `context`.
3. The draft leaves [AUTHOR: ...] placeholders where only the author can supply evidence or changes. List them so nothing is sent unfinished.
4. For new citations requested by reviewers, use `find-evidence` and `format-references`. For a requested re-check of a claim, use `check_claim`.
