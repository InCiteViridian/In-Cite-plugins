---
name: format-references
description: Formats citations and reference lists in any style from publisher metadata. Use for APA, MLA, Harvard, Vancouver, IEEE, Chicago, OSCOLA and other styles, or BibTeX and RIS exports.
---

# Format references

1. Collect DOIs or ids. If the person gives titles only, find each with `search_papers` and confirm the match with them.
2. One paper: `format_citation`. A list: `format_references` with `style` (apa, mla, chicago, harvard, ieee, vancouver, ama, nature, oscola, or any CSL style id).
3. For reference managers use `style: bibtex` or `ris`; for the whole Library use `export_library`.
4. Numbered styles (IEEE, Vancouver, AMA, Nature) must follow the order of first citation in the text. Say so, and reorder if the person gives the text.
5. List anything that couldn't be formatted, with the reason. Never hand-write a citation for it from memory.
