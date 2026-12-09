# Start here: Home Connect in Google Antigravity

This kit replaces gstack with Antigravity rules and workflows that use the same command names,
so the build steps in docs/PRD.md work as written.

## 1. One-time setup
1. Install Google Antigravity, Node.js 20+, pnpm (`npm i -g pnpm`), Docker Desktop and the
   Supabase CLI.
2. Create a GitHub repo `home-connect`, clone it, and copy everything from this kit into it
   (including the hidden `.agents` folder and `.gitignore`).
3. Download the "Home Connect MVP: PRD and Build Pack" doc as Markdown and save it as
   `docs/PRD.md`.
4. Open the folder in Antigravity (File → Open Folder). In the agent panel, check that the rules
   and workflows are listed. If they aren't, rename `.agents` to `.agent` (older versions).
5. Pick your model in the agent panel (Claude or Gemini). Use Planning mode for /office-hours and
   the reviews, and for any step marked /careful.
6. Set the review policy so the agent asks before running terminal commands, at least until
   STEP 05 is done.

## 2. Phase 0 (no code yet), in order
/office-hours → /plan-ceo-review → /design-consultation → /plan-design-review (≥7/10)
→ /plan-eng-review (≥7/10)

## 3. Build
STEP 00 is already done: AGENTS.md replaces CLAUDE.md.
Then: `/step 01`, run its "After" workflows (for example `/review`, `/qa`), commit, then `/step 02`, and so on.
Run `/refresh` at Context Refresh A, B and C (after steps 06, 12 and 18).
If something breaks: `/investigate`.

## Command map (gstack → this kit)
| gstack | Antigravity workflow |
| --- | --- |
| /gstack-upgrade | not needed |
| /office-hours, /plan-ceo-review, /design-consultation, /plan-design-review, /plan-eng-review | same names |
| /review, /qa, /careful, /cso, /investigate | same names |
| /ship, /canary, /land-and-deploy, /document-release, /retro | same names |
| pasting a step prompt | /step NN |
| Context Refresh prompt | /refresh |
