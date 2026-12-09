---
description: Watch a risky release after it goes out.
---
1. After deploy, open the production URL and run the weekly-loop smoke test: sign in with a test number, view a week, tick an activity, check the teacher's progress view.
2. For 30 minutes, watch Sentry errors, Vercel function errors and logs, and the latest notification_jobs results (failed vs sent).
3. If error rates rise or a core flow fails, recommend a rollback with the exact Vercel command, and wait for approval.
4. Report: healthy, or not healthy and why.
