# Add a short CLAUDE.md

Priority: low
Source: `.planning/audits/drift-2026-12-29.md` D7
Evidence: none at the repo root; rules are only in `dawn-chrome.json:2` and `functions/_middleware.js:1-4`

Do: follow `~/.claude/claude-md-standard.md`. Cover the header/footer sync, the publish allowlist and its `sync`, the analytics sync, the rule that copied shared code needs a CI check, and the lack of tests.

Done when: an agent can add a site file and pass CI using CLAUDE.md alone.
