# Deployment and Rollout Readiness

Use this before enabling a solution in a customer environment. Operational
readiness means that the system can be changed, observed, supported, and
recovered by an identified owner.

## Release details

- Customer or team:
- Solution:
- Version:
- Environment:
- Rollout owner:
- Customer approver:
- Planned rollout date:
- Review date:

## Readiness checklist

### Outcome and scope

- [ ] Customer outcome and acceptance criteria are documented.
- [ ] In-scope and out-of-scope behavior is confirmed.
- [ ] Evaluation results meet the agreed decision rule.
- [ ] Known limitations have been explained.

### Architecture governance

- [ ] The relevant ADRs are linked.
- [ ] ARB, or equivalent architecture review, was assessed.
- [ ] Required architecture review is complete, or its conditions and owner are
      recorded.
- [ ] Customer-facing commitments match the reviewed scope.

### Access and security

- [ ] Required accounts, roles, and permissions are approved.
- [ ] Data handling and retention are understood.
- [ ] Secrets and credentials have an owner and rotation path.
- [ ] Network, environment, and deployment boundaries are confirmed.
- [ ] Security or privacy review is complete, or the remaining decision is named.

### Technical operation

- [ ] Dependencies and integrations have been tested.
- [ ] Configuration is recorded and reproducible.
- [ ] Logs, metrics, traces, or audit evidence are available.
- [ ] Alerts have an owner and an actionable response.
- [ ] Rate, quota, latency, and cost limits are understood.
- [ ] Human approval or escalation behavior is tested.

### Support and recovery

- [ ] Operating owner is named.
- [ ] Support path and escalation path are documented.
- [ ] Known failure modes have a response.
- [ ] Rollback or disablement procedure is tested.
- [ ] Evidence needed for investigation is preserved.
- [ ] Customer communication plan is ready.

## Milestones and risks

| Milestone | Exit condition | Owner | Date | Risk or dependency |
|---|---|---|---|---|
| Setup |  |  |  |  |
| Pilot |  |  |  |  |
| Limited rollout |  |  |  |  |
| General use |  |  |  |  |

| Risk | Likelihood | Impact | Mitigation | Owner | Trigger |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

## Rollout plan

- Initial users or workflow slice:
- Traffic, volume, or access limit:
- Observation period:
- Expansion condition:
- Pause condition:
- Rollback trigger:
- Customer update cadence:

## Go / no-go decision

- Decision:
- Evidence reviewed:
- Remaining exceptions:
- Why the remaining risk is acceptable or not:
- Approver:
- Date:

## Post-rollout review

- First review date:
- Adoption measure:
- Reliability measure:
- Customer feedback owner:
- Product feedback owner:
- Handoff status:
