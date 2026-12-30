---
name: command-doc-translation
description: 'Use when translating a 4D language command page (docs/commands, docs/commands-legacy, docs/language-legacy) into fr, es, ja or pt, to know what must not be translated (parameter names, etc.).'
---

# Language Command Translation (all languages)

When translating a language command page into any language (`fr`, `es`, `ja`, `pt`):

- Do not translate parameter names. They are identifiers and must stay identical to the English source in every language. For example, `selectable` stays `selectable`, `sync` stays `sync`.
  - This applies to the syntax line (`**COMMAND** ( {*sync* : Boolean} )`), the parameter table (first column), and every mention of the parameter in the description, notes, examples and history (for example `*sync*`).
- Translate only the parameter table header (Parameter / Type / Description), the parameter descriptions, and the prose.
- Keep types (`Boolean`, `Text`, `Object`...), command names, constants and code unchanged.
- Do not translate the title of an external page cited in "See also" (for example a blog post); only translate the descriptive label next to it (for example "(blog post)").
