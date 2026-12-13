# Agent Change and Provenance Review

Use this record when an agent helps create, modify, review, or explain a
customer-facing workflow, code change, configuration change, or learning
artifact.

**Provenance** means the record of where a decision, change, or piece of
evidence came from. A conversation transcript can support provenance, but it
is not automatically the authoritative specification.

## Change details

- Change or decision:
- Customer or internal workflow:
- Change owner:
- Review owner:
- Date and revision:
- Related task, issue, pull request, or decision record:

## Why the change exists

- Decision this change should support:
- Failure cost if the change is wrong:
- Problem or evidence that prompted the change:
- What is explicitly out of scope:

## Evidence sources

| Source | Owner | Revision or date | What it supports | Access and retention boundary |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

Record whether the source is a customer observation, approved requirement,
test result, agent conversation, implementation artifact, or human decision.
Do not treat an agent-generated summary as a reference label without review.

## Accepted interpretation

- What was accepted:
- What was rejected or left unresolved:
- Why this interpretation won:
- What would change the decision:
- Authoritative record:

The authoritative record should be a short specification, decision record,
architecture record, or approved change description that another person can
review without replaying the entire agent conversation.

## Agent-assisted work

- Agent or workflow identity:
- Model, tool, and harness revisions:
- Permissions and data boundary:
- Conversation or run identifier, if retained:
- Retention, access, redaction, and deletion rules:
- Human review completed by:

Do not place private prompts, credentials, customer data, or raw protected
traces in a public repository. Store only the minimum metadata needed to
reconstruct the decision safely.

## Verification before acceptance

- [ ] The task or decision is clearly stated.
- [ ] The proposed change is within the declared scope.
- [ ] The relevant tests, evaluation cases, or customer checks were rerun.
- [ ] An unchanged control or previous revision was available for comparison.
- [ ] Negative controls or known failure cases were considered.
- [ ] Permissions, side effects, and rollback or disablement are understood.
- [ ] The receiving operator or learner can use the result without the original
      agent conversation.
- [ ] The remaining uncertainty and next useful test are recorded.

## Decision

- [ ] Accept
- [ ] Accept with conditions
- [ ] Revise and retest
- [ ] Hold
- [ ] Reject

- Decision rationale:
- Follow-up owner:
- Review date:

## What this record does and does not prove

This record shows how a bounded change was interpreted, reviewed, and connected
to evidence. It does not prove production readiness, customer impact, model
quality, or that a conversation transcript is complete or immutable.
