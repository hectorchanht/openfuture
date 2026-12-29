# Give visitors a working analytics opt-out on this site

Priority: medium
Source: `.planning/audits/drift-2026-12-29.md` D2
Evidence: `index.html:62` promises one; `setOptOut` (`:240`) is never called

Do: first confirm in a browser that the opt-out on dawnstudio.app/privacy does not reach this subdomain. If so, fix it once in the shared footer or privacy page rather than only here.

Done when: a visitor can opt out for this site, and no PostHog request leaves the page afterwards.
