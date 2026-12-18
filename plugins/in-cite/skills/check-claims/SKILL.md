---
name: check-claims
description: Checks whether a cited source actually supports a sentence. Use for 'does this paper say that', citation accuracy, or before relying on a secondary citation.
---

# Check claims against sources

1. Get the exact sentence and its source (a DOI, or the source text pasted for reports, books and standards).
2. Call `check_claim`. It reads the source and returns supported, partially supported or not supported, with the passage it relied on.
3. Report the verdict, the explanation, and quote the passage. If partially supported, suggest a rewording that matches the source.
4. For many sentences, check the ones that carry the argument first (numbers, causal claims, 'X shows Y'). Each check uses the person's Claim Check allowance.
5. If the sentence has no source yet, use `find-evidence`, or `find_supporting_passages` to search their own uploaded documents.
