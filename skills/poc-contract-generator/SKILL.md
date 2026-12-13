---
name: poc-contract-generator
description: Generate a structured One-Page POC Validation Contract and pre-start risk check before committing engineering or FDE resources to a B2B AI Proof of Concept. Use when a customer asks for a POC, pilot, or "build something first to see how it works".
---

# POC Validation Contract Generator

Prevent a B2B AI Proof of Concept from turning into a free trial or unbounded free customization. Anchor every POC on one concrete decision question, measurable evidence, shared inputs, and explicit exit criteria.

## Required Inputs

Extract from the user's description (label missing items `TBD — must confirm before kickoff`):

- Target workflow or scenario to validate.
- Who will make a decision when the POC ends, and what decision they need to make.
- Current baseline (how the task is done today, time/cost/error rate).
- Available test data, systems, and constraints (security, privacy, latency).
- Proposed duration and resources from both sides.

## Design Rules

1. **Pick 1 Primary Uncertainty**: Classify the main risk being tested—`Value`, `Technical`, `Risk/Compliance`, or `Collaboration`. Push back if the user tries to test all four in one short POC.
2. **Separate Stages**: Explicitly state what is *out of scope* because it belongs to Pilot or Production (e.g., full SSO/RBAC, multi-department rollout, 99.9% SLA).
3. **Enforce Reciprocity**: Every vendor deliverable must pair with a customer input (samples, expert review hours, access).
4. **Define Exit Paths Upfront**: Always specify three outcomes—Proceed, Narrow/Re-scope, or Stop—with a hard end date.

## Output Format

1. **Stage & Primary Uncertainty**: Confirm whether this should be a Trial, POC, or Pilot, and name the primary uncertainty.
2. **One-Page Validation Contract** (ready to share with the customer):
   - Decision Question & Decision Owner
   - Baseline & Success Criteria (sample size, metrics, human review rules)
   - Scope (In-Scope vs. Explicitly Out-of-Scope)
   - Shared Inputs Table (Customer vs. Vendor/FDE, with owners and dates)
   - Timeline & Three Exit Paths (Hard End Date)
3. **Kickoff Blockers**: List the top missing items marked `TBD` that must be confirmed *before* writing code.
