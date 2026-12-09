---
description: Test the app like a real user in the browser.
---
1. Make sure `pnpm dev` is running (start it if not) and the local Supabase is up with seed data.
2. Use the browser at a 390x844 phone viewport. Walk through every screen touched by the latest step as each relevant role (admin, teacher, parent, child mode).
3. Try the happy path, then: empty states, wrong input, double taps, slow network, offline (if relevant), going back, and refreshing mid-flow.
4. Check that light and dark mode both look right, keyboard focus is visible, and nothing scrolls sideways.
5. Take screenshots of each screen as an artifact.
6. Report bugs with steps to reproduce, then fix them after approval and re-test. Add a Playwright test for any bug found.
