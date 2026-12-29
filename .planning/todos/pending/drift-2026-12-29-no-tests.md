# Add a first test setup

Priority: low
Source: `.planning/audits/drift-2026-12-29.md` D10
Evidence: no test files; plan in `.planning/audits/coverage-2026-12-28.md`, "Next step"

Do: add `node --test` files in `tests/` plus a CI step. Start with the language toggle, analytics opt-out and the middleware 404 response. Do the analytics update first, because it fixes the `session_end` bug.

Done when: `node --test` passes locally and in CI, and `dawn-publish.mjs check .` still passes.
