---
name: work-with-library
description: Manages the person's In-Cite Library and notes. Use to save, find, remove or export papers, or to keep research notes linked to papers.
---

# Work with the Library and notes

- Save papers: `add_to_library` with DOIs or ids. List or filter: `list_library`. Remove: `remove_from_library` only after the person confirms.
- Export: `export_library` in any style, BibTeX or RIS.
- Notes: `create_note` (link a paper with `paper_id`), `list_notes`, `get_note`, `update_note`, and `delete_note` only after confirmation.
- When summarising saved papers, call `get_papers` with `include_abstracts` rather than relying on titles.
- Link the person to their Library on in-cite.com when a visual view would help.
