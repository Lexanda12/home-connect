---
description: Merge to main and deploy to production safely.
---
1. Confirm the PR is approved and every check is green.
2. If there are new migrations, run /careful first, then apply them to production with `supabase db push`, after a backup.
3. Merge to main and wait for the Vercel production deploy to finish.
4. Run /canary.
5. Note the release in docs/progress.md.
