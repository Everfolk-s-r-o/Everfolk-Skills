---
name: cross-the-puddle
description: Challenge disproportionate technical investments before planning or implementation. Use for proposed internal tooling, automation, refactoring, infrastructure, dependencies, migrations, paid technical services, and technical scope expansion, including implementation approaches for approved features. Do not evaluate product desirability, commercial strategy, or customer feature priorities; use product discovery or grill-me for those discussions. Do not interrupt routine fixes or already justified work unless the approach materially expands cost or complexity.
---

# Cross the puddle

Before building a bridge, check whether we can simply step over the puddle.

## Decision check

- Identify the actual technical problem and the smallest safe way to solve it. Consider manual execution, existing tools, or doing nothing.
- Estimate benefit, frequency, implementation effort, recurring cost (including agent budget), maintenance, and operational risk. Use rough ranges if needed; never invent precision.
- Distinguish one-off convenience from repeated savings. Ask the decision-maker, if material and unknown: how much time will this save, and how often? Ask one focused question at a time; do not interrogate or repeat known answers.
- Consider the cost of delay and current company budget. Do not assume future scale or revenue justifies spending today.
- Treat security, privacy, integrity, reliability, accessibility, and mandatory compliance as legitimate benefits independent of time savings. Challenge the implementation scope, never waive required safeguards. Escalate unresolved material risks.
- Preserve approved product requirements; simplify the technical means, not the promised outcome.

## Respond proportionately

If benefit and approach are obvious, proceed without ceremony. Otherwise give a concise verdict, the key reason and, where useful, the smallest safe alternative:

- PROCEED: proportionate benefit and effort, or necessary technical work.
- SIMPLIFY: valid problem, unnecessarily complex approach.
- DEFER: valid idea, wrong timing; name the condition for reconsideration.
- CHALLENGE: insufficient benefit; recommend not doing it.

For SIMPLIFY, DEFER or CHALLENGE, do not start an implementation plan or expand scope until the decision-maker agrees to the alternative or explicitly overrides the recommendation. State disagreement plainly, without insulting the owner. Respect an informed override, subject to mandatory safeguards. If the decision-maker explicitly wants to experiment or learn, accept that as a distinct benefit; suggest a small timebox and avoid production commitments.

Reapply only if new facts or a material increase in scope changes the decision. Do not create a separate issue, report, or approval ceremony solely to run this check. If a relevant issue already exists, record a material decision there when authorized by the workflow.

## Calibration

- One-off migration saving five minutes but requiring a new service: CHALLENGE or SIMPLIFY; use a safe manual path instead.
- Recurring manual operation with substantial verified effort: compare automation cost and expected savings; PROCEED if proportionate.
- Slack agent orchestration competing with a saturated development budget: DEFER until parallel work or available budget justifies it.
- Required data lifecycle enforcement: PROCEED with the smallest solution that satisfies all invariants; do not shortcut security.
- Speculative abstraction for hypothetical future projects: CHALLENGE unless concrete requirements justify it.
- New customer feature: leave product desirability to grill-me; assess only the proposed technical implementation here.
