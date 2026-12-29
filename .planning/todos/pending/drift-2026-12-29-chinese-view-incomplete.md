# Finish the Chinese view and set the page language

Priority: medium
Source: `.planning/audits/drift-2026-12-29.md` D3
Evidence: `index.html:2`, `:47-50`, `:61`

Do: translate the status line, h1, headings and roadmap, and set `document.documentElement.lang` when the language changes. Load `impeccable` first. The README now defaults to Traditional Chinese (`e0f67e3`) while the page defaults to English: decide whether the page should follow.

Done when: the Chinese view has no untranslated sentence, and `<html lang>` matches the language shown.
