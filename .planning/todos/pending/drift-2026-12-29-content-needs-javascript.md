# Put the END GOAL and STATUS text in the HTML itself

Priority: medium
Source: `.planning/audits/drift-2026-12-29.md` D4
Evidence: `index.html:48-49` are empty until the script at `:61` runs; `README.md:9` says the page carries them

Do: write the default-language text inside both elements and keep the script for switching.

Done when: `curl -s https://openfuture.dawnstudio.app/` shows both texts as element content, not only in `data-` attributes.
