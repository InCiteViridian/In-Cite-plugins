---
name: ask-my-documents
description: Answers questions from the person's uploaded PDFs and texts with page citations, and extracts data from them. Use for 'what does my paper say', extracting study details, or finding a quote to cite.
---

# Ask my documents

1. Call `list_my_documents` to find the right documents and their ids. To add a pasted text, use `add_text_document` (PDFs are uploaded on in-cite.com).
2. Questions: `ask_my_documents` with `document_ids`, a `folder_id`, or `whole_library: true`. Answers come only from those documents, with page numbers; keep the page citations in your reply.
3. Exact wording: `read_document_page`.
4. Structured details (sample size, design, effect size...): `extract_from_document` with up to 10 named fields.
5. A sentence that needs a citation: `find_supporting_passages`.
6. If the documents don't answer the question, say so. Do not fill gaps from general knowledge without labelling it as such.
