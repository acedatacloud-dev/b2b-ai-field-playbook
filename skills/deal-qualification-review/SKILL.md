---
name: deal-qualification-review
description: Evaluate a B2B AI customer conversation, meeting transcript, or deal summary using Gate 0 (Trust Depth × Asset Sensitivity) and the Six-Gate Demand Qualification framework. Use after a discovery call or before committing pre-sales, FDE, data/post-training, or POC engineering resources to decide whether to proceed, partner, narrow scope, or pause.
---

# Deal Qualification Review (B2B AI)

Assess a B2B AI opportunity rigorously before recommending heavy pre-sales, proposal writing, data/post-training work, or POC investment. Separate confirmed facts from assumptions.

## Required Inputs

Extract from the user's notes or ask only for what is missing:

- Customer context (industry, team/department, current workflow).
- Current trust depth (cold outreach, warm partner/referral intro, existing customer, or deep aligned partnership) and how sensitive the target business asset is.
- What the customer actually said or did (quotes, artifacts, prototypes, budget signals).
- Who attended and what roles are still missing (buyer, user, champion, procurement channel, risk/result owner).
- What the customer is asking for next (demo, proposal, free POC, fine-tuning/post-training, workshop, quote).
- Your team's proposed next investment (hours, roles, cost).

Mark any missing item as `unknown`—never assume a missing role, trust level, or budget exists.

## Evaluation Framework

### Gate 0: Trust Depth × Asset Sensitivity (Pre-Check)
- **Trust Depth**: `Cold` / `Warm Intro` / `Existing Credit` / `Deep Interest Alignment`
- **Asset Sensitivity**: `Low (peripheral efficiency)` / `Medium (localized workflow & redacted samples)` / `High (core business data, expert know-how, production system, or post-training)`
- **Rule**: If Trust Depth is `Cold` while Asset Sensitivity is `High`, flag a **Trust-Asset Mismatch** immediately. Do not recommend a heavy custom proposal or free POC; recommend either narrowing to a low-trust entry wedge or partnering with a channel/ecosystem player who already holds customer trust.

### Six Gates (aligned 1-to-1 with Module 01/01)
Score each gate as `Pass`, `Partial`, `Missing`, or `Blocked` with one line of evidence:

1. **Real Business Problem (真实问题)**: Who does this work today, how often, and why is generative AI actually needed (versus rules, BI, or existing software)?
2. **Value Logic (价值逻辑)**: What is the current baseline, and what specific outcome (cost, quality, speed, risk, or business result) will improve?
3. **Cost & Budget (成本与预算)**: Where does the budget come from, are total costs (systems, people, data, collaboration) understood, and who has authority to continue or stop?
4. **Internal Alignment (内部协同)**: Who is the outcome owner, and who can mobilize business, IT, data, security, procurement, and external partners?
5. **Execution & Verification (执行与验证)**: Can representative data, permissions, interfaces, domain knowledge, human review, and acceptance criteria actually be put in place?
6. **Ongoing Ownership & Sustainment (持续承接)**: Is leadership committed beyond a one-off pilot, and once live, who will change the workflow, operate the system, and own the outcome?

## Classification Rules

- **Trust-Asset Mismatch / AI Interest**: Cold trust targeting high-sensitivity assets, OR <= 2 gates passed. Do **not** recommend custom POC or heavy proposal.
- **Real Demand (Unqualified)**: Real pain exists (Gates 1–2 pass), but trust, roles, data, or commitment are missing. Recommend a lightweight gap-closing or partner-alignment action.
- **Qualified Opportunity**: Trust matches asset sensitivity and Gates 1–5 are mostly Pass/Partial with a clear decision owner and reciprocal commitment. Ready for a scoped Validation Contract / POC.

## Output Format

Return a concise, structured review:

1. **Verdict**: `Trust-Asset Mismatch` / `AI Interest` / `Real Demand (Unqualified)` / `Qualified Opportunity` (1-sentence rationale).
2. **Gate 0 Check**: Trust Depth vs. Asset Sensitivity + whether a partner/channel/internal champion is needed.
3. **Six-Gate Scorecard**: Markdown table (`Gate | Status | Evidence / Gap`).
4. **Role & Ecosystem Gap**: Who is present vs. missing (Buyer / User / Champion / Procurement Channel / Delivery Partner / Outcome Owner).
5. **Top 3 Questions for the Next Conversation**: Specific, non-generic questions that unlock the biggest unknown.
6. **Lightest Effective Next Step**: One concrete action (or partner/referral move) with owner, deliverable, and an explicit stop/pause condition.
7. **Warning**: Flag any risk of slipping into free consulting, premature post-training, or milestone theater.
