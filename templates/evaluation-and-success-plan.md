# Evaluation and Success Plan

Use this before calling a prototype or deployment successful. An evaluation is
a structured test of whether the solution meets its intended behavior. A
successful evaluation needs a baseline, representative cases, a decision rule,
and an owner for acting on the result.

## Evaluation details

- Customer or team:
- Workflow or capability:
- Version under test:
- Evaluation owner:
- Customer reviewer:
- Date created:
- Review date:

## Decision to support

- What decision will this evaluation support?
- What would make us continue?
- What would make us revise the solution?
- What would make us stop or roll back?

## Baseline

- Current workflow or alternative:
- Current quality or success measure:
- Current latency or cycle time:
- Current cost:
- Current failure rate:
- Current user or operator experience:
- Baseline evidence:

## Representative test set

The test set should reflect real use, including normal cases, important
exceptions, difficult cases, and cases where the system should ask for human
help or abstain.

| Case ID | Scenario | Expected behavior | Risk level | Source or evidence |
|---|---|---|---|---|
|  |  |  |  |  |

- What makes these cases representative?
- Which important cases are missing?
- Which cases must remain private or synthetic?

## Measures and thresholds

| Measure | Definition | Baseline | Target | Minimum acceptable | Evidence source | Owner |
|---|---|---:|---:|---:|---|---|
| Task success |  |  |  |  |  |  |
| Quality or correctness |  |  |  |  |  |  |
| Reliability |  |  |  |  |  |  |
| Latency |  |  |  |  |  |  |
| Cost |  |  |  |  |  |  |
| Safety or policy compliance |  |  |  |  |  |  |
| User or operator adoption |  |  |  |  |  |  |

## Failure analysis

- What failure would be most harmful?
- What failure is recoverable?
- What should trigger human review?
- What evidence must be retained?
- How will we distinguish a bad result from a bad evaluator or incomplete test?
- What monitoring will continue after rollout?

## Evaluation procedure

1. Prepare the test set and baseline.
2. Run the candidate and record outputs, errors, latency, and cost.
3. Review failures and disagreement cases.
4. Check the measures against the decision rule.
5. Record limitations and missing evidence.
6. Decide whether to continue, revise, pause, or roll back.

## Decision rule

- Continue when:
- Revise when:
- Pause when:
- Roll back when:
- Decision owner:

## Results

- Date run:
- Version tested:
- Results summary:
- Important failures:
- Missing evidence:
- Customer interpretation:
- Decision:
- Follow-up owner and date:

## Limitations

- What this evaluation proves:
- What it does not prove:
- Which users, workflows, environments, or risks remain untested:
