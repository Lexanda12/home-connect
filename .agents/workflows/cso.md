---
description: Security and privacy review (Chief Security Officer view).
---
Review the whole repo, focusing on what changed recently:
1. RLS: every table has RLS on and policies match the table in PRD section 5; run `pnpm db:test`.
2. Secrets: grep the code and the built client bundle (`.next/static`) for keys; check `.env.example` is complete and `.env*` files are git-ignored.
3. Auth: OTP rate limits, session handling, middleware coverage of /admin, /teacher, /family.
4. Input: Zod on every server action and route handler; length limits; no raw SQL built from user input.
5. AI: only topic and age group sent; output validated; prompt injection from the topic can't leak data.
6. Child safety: everything in `.agents/rules/privacy-and-safety.md`.
7. Headers: CSP, HSTS, frame-ancestors.
Write findings to docs/security.md as CRITICAL / HIGH / MEDIUM / LOW with fixes. Fix CRITICAL and HIGH after approval.
