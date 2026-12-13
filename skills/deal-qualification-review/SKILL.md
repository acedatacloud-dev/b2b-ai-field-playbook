---
name: deal-qualification-review
description: Evaluate a B2B AI customer conversation, meeting transcript, or deal summary using the Six-Gate Demand Qualification framework. Use after a discovery call or before committing pre-sales, FDE, or POC engineering resources to decide whether a signal is merely AI interest, real demand, or a qualified opportunity, and what the lightest effective next step should be.
---

# Deal Qualification Review (B2B AI)

Assess a B2B AI opportunity rigorously before recommending heavy pre-sales, proposal writing, or POC investment. Separate confirmed facts from assumptions.

## Required Inputs

Extract from the user's notes or ask only for what is missing:

- Customer context (industry, team/department, current workflow).
- What the customer actually said or did (quotes, artifacts, prototypes, budget signals).
- Who attended and what roles are still missing (buyer, user, champion, risk/result owner).
- What the customer is asking for next (demo, proposal, free POC, workshop, quote).
- Your team's proposed next investment (hours, roles, cost).

Mark any missing item as `unknown`—never assume a missing role or budget exists.

## Evaluation Framework (Six Gates)

Score each gate as `Pass`, `Partial`, `Missing`, or `Blocked` with one line of evidence:

1. **Concrete Business Problem**: Is there a specific, recurring or high-impact workflow, not just "we want to try AI"?
2. **Economic & Value Logic**: Does the expected value/risk reduction plausibly justify the transformation cost?
3. **Role Alignment**: Are the buyer, end-user, champion, and outcome owner identified (and are their incentives aligned)?
4. **Data & System Feasibility**: Are representative samples, permissions, and system boundaries realistically accessible?
5. **Reciprocal Commitment**: Is the customer willing to invest real time, data, or budget—not only asking for free work?
6. **Priority & Decision Window**: Is there a clear decision owner and timeline in the current planning cycle?

## Classification Rules

- **AI Interest**: High curiosity or strategic slogan, but <= 2 gates passed. Do **not** recommend custom POC or heavy proposal.
- **Real Demand (Unqualified)**: Real pain exists (Gates 1–2 pass), but roles, data, or commitment are missing. Recommend a lightweight gap-closing action.
- **Qualified Opportunity**: Gates 1–5 are mostly Pass/Partial with a clear decision owner and reciprocal commitment. Ready for a scoped Validation Contract / POC.

## Output Format

Return a concise, structured review:

1. **Verdict**: `AI Interest` / `Real Demand (Unqualified)` / `Qualified Opportunity` (1-sentence rationale).
2. **Six-Gate Scorecard**: Markdown table (`Gate | Status | Evidence / Gap`).
3. **Role Map Gap**: Who is present vs. who is missing (Buyer / User / Champion / Outcome Owner).
4. **Top 3 Questions for the Next Conversation**: Specific, non-generic questions that unlock the biggest unknown.
5. **Lightest Effective Next Step**: One concrete action with owner, deliverable, and an explicit stop/pause condition.
6. **Warning**: Flag any risk of slipping into free consulting or unverified milestone theater (e.g., mistaking "let's schedule another demo" for commercial progress).
