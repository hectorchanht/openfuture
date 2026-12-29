# Add a sitemap, robots.txt and structured data

Priority: medium
Source: `.planning/audits/drift-2026-12-29.md` D5
Evidence: `index.html:1-12` has no JSON-LD; live `/sitemap.xml` is 404. `/robots.txt` answers 200 with comments only, and is not a file in this repo

Do: add `sitemap.xml`, a `robots.txt` that points to it, and a JSON-LD block. Run `dawn-publish.mjs sync .` so the new files are on the allowlist.

Done when: both files answer 200 on the live site, the JSON-LD validates, and `dawn-publish.mjs check .` passes.
