# FDE customer delivery templates

FDE means **Forward Deployed Engineer**: a customer-facing engineer who helps
understand a real operating problem, build and deploy a useful solution, and
turn reusable lessons back into product and engineering work.

Use these templates as a connected set. Do not complete every document for every
engagement; create the smallest evidence set that supports the next decision.

## Recommended sequence

```text
Charter → Discover → Map → Specify → Decide → Evaluate → Review → Deploy → Adopt → Learn
```

When an agent contributes to the work, add the
[Agent Change and Provenance Review](agent-change-and-provenance-review.md)
where it helps preserve the accepted interpretation, evidence boundary, and
human decision. Use the smallest useful record; do not retain an entire agent
conversation when a reviewed specification or decision record is sufficient.

### 1. Frame the engagement

Use the [Engagement Charter](engagement-charter.md) before the first working
session when the goal, decision owner, scope, access, or success condition is
not yet clear.

### 2. Discover the customer problem

Use the [Customer Discovery and Solution Working Session](customer-discovery-and-solution-working-session.md)
to understand the outcome, current workflow, requirements, ambiguity, evidence,
tradeoffs, and agreed next action.

### 3. Map the workflow and system

Use the [Workflow and System Map](workflow-and-system-map.md) when the problem
crosses people, process steps, applications, APIs, data, or deployment
boundaries. This keeps the team from designing against only the first symptom.

### 4. Turn discovery into a technical direction

Use the [Requirements and Solution Brief](requirements-and-solution-brief.md)
to record the problem statement, requirements, proposed approach, interfaces,
risks, acceptance criteria, and explicit non-goals.

### 5. Record the architecture decision

Use the [Architecture Decision Record](architecture-decision-record.md) for a
significant technical choice. The ADR records context, alternatives, the
decision, tradeoffs, consequences, and conditions that would cause the decision
to be revisited.

### 6. Prepare an architecture review when needed

Use [Architecture Review Readiness](architecture-review-readiness.md) when the
customer or organization has an ARB, or Architecture Review Board, process.
The packet prepares evidence for authorized reviewers; it does not claim
approval before those reviewers make and record the decision.

### 7. Validate a proposed solution

Use the [Technical Validation and POC Plan](technical-validation-and-poc-plan.md)
for a time-boxed proof of concept or technical validation. It defines the
customer decision, scope, evidence, technical win, and exit or expansion path.

### 8. Map stakeholders and account ownership

Use the [Customer Stakeholder and Account Map](customer-stakeholder-and-account-map.md)
to identify decision authority, users, operators, sponsors, buyers, security
owners, concerns, and communication needs.

### 9. Define success before claiming success

Use the [Evaluation and Success Plan](evaluation-and-success-plan.md) to define
the baseline, representative test cases, measures, thresholds, evidence owner,
and decision rule. An evaluation is a structured test of whether the solution
meets its intended behavior.

### 10. Prepare for rollout

Use the [Deployment and Rollout Readiness](deployment-and-rollout-readiness.md)
checklist before enabling a solution in a customer environment. It covers
access, security, monitoring, support, milestones, risk, rollback, and the
go/no-go decision.

### 11. Transfer ownership and drive adoption

Use the [Handoff and Adoption Runbook](handoff-and-adoption-runbook.md) when the
customer or an internal operating team will own the solution after delivery.
Handoff is not complete until the new owner can operate, support, measure, and
improve the workflow.

### 12. Turn field work into reusable learning

Use the [Field-to-Product Feedback](field-to-product-feedback.md) record when a
customer need, workaround, failure pattern, or enablement gap could improve the
product or help the next customer start faster.

Separate what is reusable from what is local to one customer, repository, or
deployment. A reusable pattern should include its evidence boundary and
limitations; a local workaround should remain labeled as local.

## Optional: review a failure

Use the [Incident and Reliability Review](incident-and-reliability-review.md)
after a meaningful failure, near miss, or reliability concern. It complements
the deeper operational guidance in the
[Agent Assurance Harness](https://github.com/julie-elkins/agent-assurance-harness).

## Minimum useful set

For a small engagement, start with:

1. [Customer Discovery and Solution Working Session](customer-discovery-and-solution-working-session.md)
2. [Requirements and Solution Brief](requirements-and-solution-brief.md)
3. [Evaluation and Success Plan](evaluation-and-success-plan.md)
4. [Deployment and Rollout Readiness](deployment-and-rollout-readiness.md)
5. [Handoff and Adoption Runbook](handoff-and-adoption-runbook.md)

Add the [Agent Change and Provenance Review](agent-change-and-provenance-review.md)
when an agent-assisted change needs a visible interpretation and review trail.

The goal is not paperwork. The goal is a defensible chain from customer need to
technical decision, evidence, ownership, and reusable learning.

## Role-specific conversation and enablement artifacts

- [Executive Technical Briefing](executive-technical-briefing.md) -- help
  sponsors make a decision using outcome, value, evidence, risk, and a 30/60/90
  day path.
- [Technical Workshop and Enablement Plan](technical-workshop-and-enablement-plan.md)
  -- design a customer workshop or training session around observable task
  performance.
- [Customer Success and Value Review](customer-success-and-value-review.md) --
  connect the original outcome to adoption, reliability, business impact, and
  the next improvement decision.
