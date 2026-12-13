---
name: assess-agent-task-fit
description: Assess whether a concrete workplace task is suitable for an AI agent before execution. Use when an employee asks if a task should be delegated to an agent, which product or permission level to use, how risky it is, or what the safest first trial should be.
---

# Assess Agent Task Fit

Evaluate the task before attempting it. Do not execute the task unless the user separately asks for execution.

## Required inputs

Extract or request only what is missing:

- task goal and intended deliverable;
- intended audience and business use;
- input materials and data classification;
- required files, browser, network, scripts, systems, or permissions;
- actions that may write, send, publish, delete, pay, approve, or modify records;
- how a person can verify the result;
- frequency and potential reuse.

If an input is unknown, label it `unknown`; do not infer that it is safe.

## Assessment

Evaluate seven dimensions:

1. **Value**: meaningful time, quality, or access improvement.
2. **Task clarity**: clear goal, inputs, output, and completion criteria.
3. **Verifiability**: a responsible person can check the result.
4. **Data risk**: public, internal, confidential, or strictly restricted.
5. **Permission risk**: read-only, local write, external connection, or privileged execution.
6. **Action impact**: reversible draft versus external, destructive, financial, legal, HR, or production action.
7. **Repeatability**: one-off exploration versus stable recurring work.

Classify the task:

- `S1`: low-risk assistance using public or low-sensitivity inputs;
- `S2`: internal multi-file work with controlled environment and review;
- `S3`: system, browser, connector, script, or recurring automation access;
- `S4`: high-impact decision or action; agent may assist but may not decide or execute autonomously.

## Decision rules

- Say `start now` only when inputs, environment, verification, and human gates are clear.
- Say `start after conditions` when the task is valuable but permissions, data, or review are unresolved.
- Say `do not delegate in current form` when the task cannot be verified, depends on prohibited data, requires unapproved privileged access, or delegates a high-impact decision to the agent.
- Prefer the smallest reversible trial using copies or an isolated workspace.

## Output

Return:

1. **Decision**: start now / start after conditions / do not delegate in current form.
2. **Risk level**: S1–S4 with one-sentence rationale.
3. **Why it fits or does not fit**: evidence by the seven dimensions.
4. **Missing evidence or approvals**.
5. **Smallest safe first trial**: input, environment, deliverable, time box, and reviewer.
6. **Mandatory human confirmation points**.
7. **Next tool**: recommend `frame-agent-task`, IT/security review, or a non-agent method.

Never use the assessment as employee performance evidence.

