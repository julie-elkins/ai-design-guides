# Architecture Review Readiness

An ARB, or **Architecture Review Board**, is a governance group or equivalent
review process that checks whether a proposed design is ready for an authorized
technical decision. This template prepares the evidence; completing it is not
the same as receiving approval.

## Review details

- Customer or team:
- Proposal or solution:
- Review owner:
- Authorized decision maker:
- Required reviewers:
- Target review date:
- Review status:
- Related ADRs:

## Does this need review?

Use the organization's actual policy when one exists. If no formal ARB exists,
name the equivalent reviewers and decision owner instead of silently skipping the
decision.

- [ ] Cross-team or shared-platform impact
- [ ] New production system or material production change
- [ ] Sensitive data, security, privacy, or compliance impact
- [ ] New external integration or significant dependency
- [ ] Material cost, scale, reliability, or availability impact
- [ ] Irreversible or difficult-to-reverse decision
- [ ] Customer or executive commitment that depends on the design

- Trigger for review:
- Policy or standard applied:
- If no review is required, why:
- Who confirmed that determination:

## Pre-read packet

- [ ] Customer outcome and decision are documented.
- [ ] Workflow and system boundary are documented.
- [ ] Requirements and nonfunctional requirements are documented.
- [ ] Architecture diagram and data flow are attached.
- [ ] Relevant ADRs are attached.
- [ ] Alternatives and tradeoffs are recorded.
- [ ] Evaluation, prototype, or other evidence is attached.
- [ ] Security, privacy, and data handling impact is described.
- [ ] Operational ownership, monitoring, support, and rollback are described.
- [ ] Open risks and unresolved decisions have owners and dates.

## Review questions

- Does the design solve the stated problem?
- Are the interfaces, dependencies, and ownership boundaries clear?
- Are security, privacy, safety, and compliance risks addressed?
- Can the operating team observe, support, and recover the solution?
- Is the evidence sufficient for the decision being requested?
- What assumptions or risks must be accepted explicitly?
- What conditions must be met before implementation or rollout?

## Decision

Use only an outcome recorded by the authorized reviewer.

- Outcome:
- Decision date:
- Decision maker:
- Evidence reviewed:
- Conditions:
- Required changes:
- Follow-up owner:
- Follow-up date:

Allowed outcomes:

```text
Approved
Approved with conditions
Changes requested
Deferred
Rejected
```

## Closure

- [ ] Decision is recorded in the related ADR.
- [ ] Conditions have owners and due dates.
- [ ] Required changes are reflected in the solution brief.
- [ ] Rollout readiness reflects the decision.
- [ ] Customer-facing commitments match the approved scope.
- [ ] Review artifacts are stored where the operating team can find them.
