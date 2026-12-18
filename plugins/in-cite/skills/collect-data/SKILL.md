---
name: collect-data
description: Creates surveys and data-collection forms and reads their responses. Use when the person needs a questionnaire, consent form or feedback form for a study.
---

# Collect data

1. Draft the questions with the person: wording, type (short, para, choice, multi, number, scale), options and which are required. Include consent text in the description where needed.
2. `create_form` returns a public link to share.
3. `list_forms` shows response counts; `get_form_responses` returns the answers for analysis (see `analyze-data`).
4. `set_form_open` to stop or resume responses.
5. Remind the person to follow their ethics approval for what they collect.
