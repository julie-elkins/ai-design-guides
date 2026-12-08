# Customer Discovery and Solution Working Session

This template is for an FDE, or Forward Deployed Engineer: a customer-facing
engineer who helps solve real deployment problems and turns reusable lessons back
into product and engineering work.

Use it to understand the customer's outcome, requirements, constraints, uncertainty,
and definition of success. The meeting should end with an agreed next step, owner,
evidence needed, and open questions.

## Meeting details

- Customer:
- Date:
- Internal participants:
- Customer participants:
- Customer outcome:
- Decision this meeting should support:
- Meeting length:

## Suggested 45-minute agenda

### 0–5 minutes: Introductions and working agreement

Ask each participant:

- What is your name and role?
- What part of the problem or decision do you own?
- What would make this meeting useful for you?

Optional warm-up:

> What is one part of your current workflow that works better than expected, and
> one part that reliably makes everyone reach for coffee?

Use the warm-up only when it fits the group. With executives or a highly formal
customer, use the quick introductions without the joke.

### 5–10 minutes: Desired outcome

- What are you ultimately trying to accomplish?
- Who needs this outcome, and what decision will it enable?
- Why is this important now?
- What happens if the problem remains unresolved?
- What would a successful result look like in practical terms?

### 10–20 minutes: Current state

- How does the workflow operate today?
- What systems, tools, APIs, agents, models, or teams are involved?
- Where does the workflow succeed?
- Where does it fail, slow down, or require manual intervention?
- Can you show us a representative example?
- What evidence do you already have?
- Is the problem consistent, intermittent, or limited to certain conditions?

## Requirements and constraints

### Functional requirements

Functional requirements describe what the solution must do.

- Required user or customer workflows:
- Required integrations:
- Required inputs and outputs:
- Required automation:
- Required human review:
- Required reporting or evidence:

### Nonfunctional requirements

Nonfunctional requirements describe qualities the solution must have, such as
reliability, security, performance, scalability, and ease of operation.

- Reliability expectation:
- Performance or response-time expectation:
- Availability expectation:
- Security or privacy requirements:
- Compliance or data-location requirements:
- Observability requirements, meaning what evidence must be available about what
  the system did and why:
- Support and maintenance expectations:

### Constraints

- Budget:
- Timeline:
- Staffing:
- Existing platforms or approved technologies:
- Access limitations:
- Network or deployment limitations:
- Security or customer-environment restrictions:
- Decisions that are already fixed:

## Ambiguity and investigation

Ambiguity means that the desired outcome, cause, constraint, or evidence is not
yet clear enough to support a confident decision.

### What we know

- Confirmed customer goal:
- Confirmed system behavior:
- Confirmed constraints:
- Evidence already available:

### What we do not yet know

- Unknown requirement:
- Unknown system dependency:
- Unknown failure condition:
- Unknown ownership:
- Unknown success measure:

### Possible explanations

A hypothesis is a testable explanation for what may be causing the problem.

#### Hypothesis 1

- Explanation:
- Evidence supporting it:
- Evidence against it:
- Cheapest useful test:

#### Hypothesis 2

- Explanation:
- Evidence supporting it:
- Evidence against it:
- Cheapest useful test:

#### Hypothesis 3

- Explanation:
- Evidence supporting it:
- Evidence against it:
- Cheapest useful test:

### Evidence boundary

- What the current evidence proves:
- What the current evidence does not prove:
- What evidence would change our recommendation:

## Options and tradeoffs

### Option 1

- Description:
- Customer benefit:
- Technical risk:
- Operational cost:
- Time to validate:
- Reusable beyond this customer:

### Option 2

- Description:
- Customer benefit:
- Technical risk:
- Operational cost:
- Time to validate:
- Reusable beyond this customer:

### Recommended next step

- Recommendation:
- Why this option fits the customer's outcome:
- Main tradeoff:
- What we should test before committing:
- What we should not promise yet:

## Close and confirm

Before the meeting ends, confirm:

- The customer's priority:
- The problem we are solving:
- The evidence still needed:
- The agreed next action:
- The owner:
- The due date:
- The next meeting or review point:
- What would cause us to revisit the approach:

## Follow-up questions

Prioritize questions that could change the solution or recommendation.

### Customer outcome

- Which business or technical decision should this solution improve?
- Who is accountable for that decision?
- How will the customer know the problem is solved?

### People and ownership

- Who operates the system?
- Who is affected when it fails?
- Who approves changes?
- Who needs technical detail, and who needs an executive summary?
- Where does responsibility move between the customer and our team?

### System behavior

- What is the expected behavior?
- What actually happens?
- What is the smallest reproducible example?
- Which steps are automated, and which require human judgment?
- What happens when a tool, API, model, or dependency is unavailable?

### Risk and resilience

- What is the most serious failure mode?
- What failure can be tolerated?
- What failure must stop the workflow?
- What evidence must be preserved for investigation?
- When should the system request human review instead of continuing?

### Success and measurement

- What metric matters most?
- What baseline do we have today?
- What result would justify adoption?
- How will we distinguish usage from actual capability or business impact?
- What would make us stop, revise, or roll back the solution?

## Notes and handoff

### Decisions made

-

### Open questions

-

### Assumptions

-

### Risks

-

### Evidence requested

-

### Customer commitments

-

### Internal commitments

-

### Reusable insight

What should be documented, automated, tested, or added to the product so the next
customer does not start from zero?

## Post-meeting summary

### Customer-facing summary

- We heard:
- We confirmed:
- We still need to learn:
- We recommend:
- The next step is:
- Owner and date:

### Internal summary

- Customer problem:
- Technical context:
- Current hypothesis:
- Evidence quality:
- Product gap or reusable pattern:
- Escalation needed:
- Follow-up owner:

## Audience-specific prompts

### Executive

- What business outcome or risk is driving this work?
- What decision do you need to make?
- What would success be worth?
- What timeline or risk tolerance should guide the recommendation?

### Engineer

- What is the current architecture and data flow?
- Where can the workflow fail?
- What logs, traces, test cases, or other evidence are available?
- What interfaces or dependencies cannot change?
- What would be the safest small experiment?

### Operator or support lead

- What does a normal day look like?
- What alerts or symptoms do you see?
- What requires manual intervention?
- What information is missing during an incident?
- What would make the solution easier to operate?

## Facilitator reminder

Do not jump from the customer's first symptom to a solution. First clarify the
desired outcome, separate facts from assumptions, identify the evidence, and agree
on the smallest useful next test.

A successful meeting does not always produce an immediate fix. It produces a shared
understanding and a defensible next decision.
