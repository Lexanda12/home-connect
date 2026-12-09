---
description: Debug something that broke. Find the root cause before changing code.
---
1. Ask for (or collect) the exact error, the steps to reproduce, and what changed recently.
2. Reproduce it locally. If you can't, say so and gather more evidence (logs, Sentry, network tab).
3. Form at most 3 hypotheses and test each with evidence (logs, a failing test, git bisect).
4. Explain the root cause in plain words before fixing anything.
5. Write a failing test, fix the cause (not the symptom), and confirm the test passes and nothing else broke.
