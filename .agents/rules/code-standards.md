---
trigger: always_on
description: Code and UX standards for Home Connect. Always apply.
---
# Code standards

- TypeScript strict; no `any` without a comment explaining why.
- Every server action and route handler validates input with Zod and returns
  `{ ok: true, data }` or `{ ok: false, code, message }`.
- All week math uses the Africa/Lagos timezone via `src/lib/dates.ts`. Weeks start on Sunday.
- Phone numbers are normalised to E.164 (+234 default) via `src/lib/phone.ts`.
- Database changes only through new files in `supabase/migrations/`; never edit an applied migration.
- Every user story (US-01..US-12 in docs/PRD.md) gets at least one test that names it.

# UX standards

- Mobile first: design at 375px, max content width 560px.
- Tap targets at least 44px, body text at least 16px, WCAG 2.2 AA contrast in light and dark.
- Every save is optimistic, with rollback and a toast on failure.
- Copy is plain, sentence case, active voice, matching the prototype's wording.
- Respect `prefers-reduced-motion`.
- Use the design tokens from DESIGN.md; no hard-coded colours.
