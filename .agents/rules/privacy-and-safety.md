---
trigger: always_on
description: Child safety and privacy rules for Home Connect. Always apply.
---
# Privacy and child safety (never break these)

1. Row-level security (RLS) is ON for every table. Every new table ships with policies AND tests in
   supabase/tests proving one family cannot read another family's child, completions or notes.
2. The Supabase service-role key is used ONLY in `src/app/api/cron/**` and
   `src/app/api/webhooks/**`. Everywhere else use the signed-in user's session so RLS applies.
3. Children are stored as first name + last initial only. Never store a child's photo, birthday,
   school, address or full surname.
4. Guardians see nothing about a child until `consent_at` is set.
5. Nothing about a child (names, notes, completions, phone numbers) is ever sent to the Claude API.
   The AI receives only the lesson topic and age group.
6. No messaging of any kind with children, and no AI chat with children.
7. AI-drafted activities never reach families until a teacher taps Send.
8. Never log phone numbers or note text. Sentry must scrub them.
9. Never commit secrets. All secrets come from environment variables listed in `.env.example`.
10. Never run destructive database commands (drop, truncate, delete without where, `db reset`
    against a remote project) without explicit approval in the chat.
