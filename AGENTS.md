# Home Connect — project rules

Home Connect is a mobile-first web app (installable PWA) that carries Sunday school into the week.
Teachers assign up to 3 activities on Sunday, parents get reminders and help the child, the child
ticks off what they did, and the teacher sees progress before next Sunday. Pilot: 1 church in
Nigeria, 2-3 classes, 8 weeks.

- Full spec and build steps: `docs/PRD.md` (Part 1 = PRD, Part 2 = build steps 00-23).
- Design system: `DESIGN.md` (created by /design-consultation).
- Reference prototype (flow, copy, look): https://claude.ai/artifact/N1MJW5C2a6W7GVNGbma5tj

## Stack
Next.js 15 App Router, TypeScript strict, pnpm, Tailwind, shadcn/ui, Supabase (Postgres, phone OTP
auth, RLS), Zod, Anthropic Claude API for AI drafting, Vercel hosting + Cron, Serwist PWA, web-push,
WhatsApp Cloud API, Vitest, Playwright, Sentry.

## How we work
- Build ONE step at a time with `/step NN`. Never start a step until its "Requires" steps are done
  and its "After" workflows have passed.
- Where docs/PRD.md says CLAUDE.md, this project uses AGENTS.md instead.
- Before writing code, show a short plan and wait for approval.
- After every step: run typecheck, lint and tests; report what changed and what is left.
- Run `/refresh` at each Context Refresh point or whenever you are unsure of earlier decisions.
- Don't add features that are not in docs/PRD.md. Put ideas in `docs/next-phase.md` instead.

## Commands
- `pnpm dev` · `pnpm test` · `pnpm test:e2e` · `pnpm lint` · `pnpm typecheck`
- `pnpm db:reset` (local Supabase reset + migrations) · `pnpm db:test` (RLS tests)

## Folder structure
src/app (route groups: (public) (admin) (teacher) (family)), src/components (+ components/ui),
src/server/actions, src/server/ai, src/server/notify, src/lib, supabase/migrations,
supabase/tests, e2e/

The hard rules are in `.agents/rules/`. They always apply.
