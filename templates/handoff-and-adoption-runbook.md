# Handoff and Adoption Runbook

Use this when the customer or an internal operating team will own the solution
after delivery. Handoff is complete when the new owner can operate the system,
respond to failure, measure adoption, and make a safe change.

## Ownership

- Solution:
- Customer or team:
- Service or workflow owner:
- Technical operator:
- Support contact:
- Product contact:
- Escalation contact:
- Handoff date:
- First review date:

## What was delivered

- Customer outcome:
- Supported workflows:
- Known limitations:
- Out-of-scope workflows:
- Current version:
- Environments:

## Architecture and operation

- Architecture overview:
- Main components:
- Integrations:
- Data and permission boundaries:
- Configuration location:
- Normal operating steps:
- Scheduled tasks or maintenance:
- Cost or quota considerations:

## Monitoring and response

| Signal or symptom | Meaning | Threshold | First response | Escalation owner |
|---|---|---|---|---|
|  |  |  |  |  |

- What evidence should be collected before changing the system?
- Which failures require immediate disablement or human review?
- Where is the rollback procedure?
- How is the customer notified?

## Adoption plan

- Intended users:
- First workflow to adopt:
- Training or enablement needed:
- Documentation or examples needed:
- Adoption measure:
- Quality or business-impact measure:
- Weekly or monthly review owner:
- Adoption barrier to watch:

## Change management

- Who can approve a change?
- How is a change tested?
- What evaluation must pass before release?
- How are configuration and version changes recorded?
- What is the rollback or disablement path?
- If an agent helped make the change, where is the accepted specification or
  decision record?
- Which conversation or run metadata is retained, who can access it, and when
  is it deleted?
- Which evidence must be rerun before the new owner accepts the change?

Use the [Agent Change and Provenance Review](agent-change-and-provenance-review.md)
when the agent's contribution could otherwise make the decision or change
difficult to reconstruct.

## Training and enablement

- Audience:
- Required learning outcome:
- Demonstration or lab:
- Quick reference:
- Practice task:
- Evidence that the learner can operate the workflow:
- Trainer or support owner:

## Known issues and follow-up

| Issue or limitation | Workaround | Owner | Priority | Review date |
|---|---|---|---|---|
|  |  |  |  |  |

## Handoff confirmation

- [ ] New owner reviewed the architecture.
- [ ] New owner completed a normal operating task.
- [ ] New owner responded to a test failure or alert.
- [ ] New owner verified the evaluation and success measures.
- [ ] New owner practiced rollback or disablement.
- [ ] Documentation and access are available.
- [ ] Open issues have owners and dates.

## Reusable learning

- What should become a standard runbook step?
- What should become a training asset?
- What should become a product improvement?
- What should the next customer receive earlier?
