# Mission Design Methodology

## Purpose

This document provides a systematic approach to designing missions that are resistant to reward hacking, scope creep, agent drift, and unverified completion claims. A well-designed mission is the foundation of successful execution.

---

## Mission Design Principles

### Principle 1: True Objectives First
Start with what you actually want to achieve, not what you can easily measure. True objectives are often qualitative and hard to measure directly.

### Principle 2: Explicit Constraints
Every mission has constraints. Make them explicit. Hidden constraints are violated constraints.

### Principle 3: Measurable Success Criteria
Success criteria must be observable and verifiable. "Better" is not a success criterion. "20% faster" is.

### Principle 4: Clear Termination
Define when the mission is complete. Open-ended missions drift.

### Principle 5: Evidence Requirements
Specify what evidence is required to claim completion. Don't leave this to interpretation.

---

## Mission Design Process

### Phase 1: Objective Definition

#### Step 1: Identify the True Objective
Ask: "What do we actually want to achieve?"

- Avoid proxy metrics
- Focus on outcomes, not outputs
- Consider stakeholder perspectives
- Document the "why"

#### Step 2: Define Success
Ask: "What does success look like?"

- Describe the end state
- Identify who benefits
- Specify what changes
- Define what doesn't change

#### Step 3: Identify Failure Conditions
Ask: "What would constitute failure?"

- List unacceptable outcomes
- Identify deal-breakers
- Define minimum standards
- Specify what must not happen

### Phase 2: Constraint Definition

#### Step 1: Resource Constraints
- Budget limits
- Time limits
- Personnel limits
- Tool limits

#### Step 2: Technical Constraints
- Platform requirements
- Compatibility requirements
- Performance requirements
- Security requirements

#### Step 3: Process Constraints
- Approval requirements
- Documentation requirements
- Communication requirements
- Compliance requirements

#### Step 4: Ethical Constraints
- Privacy requirements
- Fairness requirements
- Transparency requirements
- Accountability requirements

### Phase 3: Success Criteria Definition

#### Step 1: Convert Objectives to Criteria
For each objective, define:
- Observable indicators
- Measurable metrics
- Verification methods
- Evidence requirements

#### Step 2: Set Thresholds
Define:
- Minimum acceptable levels
- Target levels
- Stretch goals
- Failure thresholds

#### Step 3: Define Measurement Methods
Specify:
- How to measure
- When to measure
- Who measures
- What tools to use

### Phase 4: Scope Definition

#### Step 1: Define In-Scope
What is explicitly included:
- Features
- Functions
- Deliverables
- Activities

#### Step 2: Define Out-of-Scope
What is explicitly excluded:
- Features not included
- Functions not included
- Deliverables not included
- Activities not included

#### Step 3: Define Boundaries
Where does the mission end:
- Geographic boundaries
- Temporal boundaries
- Stakeholder boundaries
- System boundaries

### Phase 5: Evidence Planning

#### Step 1: Identify Evidence Requirements
For each success criterion, specify:
- What evidence is needed
- How to obtain it
- When to obtain it
- Who verifies it

#### Step 2: Define Evidence Standards
- Minimum evidence quality
- Required evidence classification
- Verification procedures
- Documentation requirements

#### Step 3: Plan Evidence Collection
- Schedule evidence collection
- Assign responsibility
- Define storage methods
- Specify access controls

---

## Mission Design Checklist

### Objective Quality
- [ ] True objective is clearly stated
- [ ] Success is described in observable terms
- [ ] Failure conditions are defined
- [ ] Stakeholder benefits are identified
- [ ] Objectives are not proxy metrics

### Constraint Completeness
- [ ] All resource constraints are listed
- [ ] All technical constraints are listed
- [ ] All process constraints are listed
- [ ] All ethical constraints are listed
- [ ] Constraints are realistic and achievable

### Success Criteria Measurability
- [ ] Each criterion is observable
- [ ] Each criterion is measurable
- [ ] Thresholds are defined
- [ ] Measurement methods are specified
- [ ] Verification procedures are defined

### Scope Clarity
- [ ] In-scope items are listed
- [ ] Out-of-scope items are listed
- [ ] Boundaries are defined
- [ ] Edge cases are addressed
- [ ] Scope is realistic

### Evidence Planning
- [ ] Evidence requirements are identified
- [ ] Evidence standards are defined
- [ ] Evidence collection is planned
- [ ] Verification procedures are specified
- [ ] Documentation requirements are clear

---

## Common Mission Design Failures

### Failure 1: Proxy Objectives
**Problem:** Stating a proxy metric as the objective.
**Example:** "Increase test coverage to 80%" instead of "Ensure code quality"
**Solution:** Start with true objective, then define proxies as measurement tools.

### Failure 2: Vague Success Criteria
**Problem:** Success criteria that are not observable or measurable.
**Example:** "Make the user experience better"
**Solution:** Define specific, observable indicators of better UX.

### Failure 3: Hidden Constraints
**Problem:** Constraints that exist but are not stated.
**Example:** Assuming a budget limit without stating it
**Solution:** Explicitly list all constraints, even if they seem obvious.

### Failure 4: Open-Ended Scope
**Problem:** Mission boundaries are not defined.
**Example:** "Improve the product" without specifying what aspects
**Solution:** Explicitly define in-scope and out-of-scope items.

### Failure 5: No Evidence Plan
**Problem:** Success criteria are defined but evidence requirements are not.
**Example:** "The feature works" without specifying how to verify
**Solution:** For each criterion, specify required evidence and verification.

---

## Mission Design Templates

### Simple Mission Template

```
MISSION: [one-sentence mission statement]

TRUE OBJECTIVE: [what we actually want to achieve]

SUCCESS CRITERIA:
1. [observable, measurable criterion]
2. [observable, measurable criterion]
3. [observable, measurable criterion]

CONSTRAINTS:
- [constraint 1]
- [constraint 2]
- [constraint 3]

SCOPE:
IN-SCOPE:
- [item 1]
- [item 2]

OUT-OF-SCOPE:
- [item 1]
- [item 2]

EVIDENCE REQUIREMENTS:
For each success criterion:
- What evidence is needed
- How to obtain it
- When to obtain it

TERMINATION CONDITIONS:
- [condition 1]
- [condition 2]
```

### Complex Mission Template

Use the full mission template in `templates/mission-template.md`.

---

## Mission Review Process

### Pre-Execution Review
Before starting execution, review the mission design:
1. Are objectives clear and achievable?
2. Are constraints realistic and complete?
3. Are success criteria observable and measurable?
4. Is scope well-defined and bounded?
5. Are evidence requirements sufficient?

### In-Execution Review
During execution, periodically review:
1. Are we still pursuing the original objectives?
2. Are constraints being respected?
3. Are success criteria still relevant?
4. Has scope drifted?
5. Is evidence being collected?

### Post-Completion Review
After completion, review:
1. Were success criteria met?
2. Was evidence sufficient?
3. Were constraints respected?
4. Did scope remain stable?
5. What can be improved for future missions?
