---
description: Extra-careful mode before touching the database, auth or privacy.
---
Before making any change in this task:
1. State exactly which tables, policies, migrations, auth settings or secrets will change.
2. Never edit an applied migration; create a new one.
3. Never run destructive commands (drop, truncate, delete without where, reset against a remote project) without the user typing "approved" in the chat.
4. Show the full SQL or config diff and wait for approval.
5. After the change, run `pnpm db:reset` locally and `pnpm db:test`, and confirm every privacy test still passes.
6. Explain how to roll the change back.
