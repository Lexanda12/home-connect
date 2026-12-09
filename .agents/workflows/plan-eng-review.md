---
description: Staff engineer review of the PRD. Must score at least 7/10.
---
Read docs/PRD.md. Review as a staff engineer who has shipped multi-tenant apps with Supabase.
Check closely: the RLS model (any way one family could see another's data?), the sign-in linking trigger, the OTP flow and its failure modes, the reminder engine (idempotency, timezones, retries, caps), data model gaps, offline sync conflicts, and the cost at pilot scale.
Draw the data flow for the weekly loop as a mermaid diagram.
Score 0-10 for: correctness, security, simplicity, testability, operability. Give an overall score.
If below 7, propose exact PRD edits and apply them after approval. Write the result to docs/reviews/eng-review.md.
