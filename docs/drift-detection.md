# Drift Detection Model

## Definition

**Agent Drift:** The gradual divergence of an agent's execution from its intended mission, objectives, or constraints over time.

Drift is not a sudden failure. It is a slow accumulation of small deviations that, individually, seem reasonable but collectively result in significant misalignment.

---

## The Drift Mechanism

```
Time ──────────────────────────────────────────────►

Mission: ████████████████████████████████████████
         │
Session 1: ████████████████████
         │
Session 2: ████████████████████
         │
Session 3: ████████████████████
         │
Session 4: ████████████████████
         │
Final Output: ████████████████
         │
         ▼
SIGNIFICANT DRIFT
```

Each session starts slightly differently. Each decision introduces small deviations. The final output is far from the original mission.

---

## Drift Taxonomy

### Type 1: Objective Drift
**Definition:** The objectives being pursued shift from the original objectives.
**Example:** A mission to "improve user onboarding" becomes "redesign the entire user interface."
**Detection:** Compare current objectives to original objectives.

### Type 2: Constraint Drift
**Definition:** Constraints are gradually relaxed or forgotten.
**Example:** A budget constraint of $500 is exceeded because "this one tool is really necessary."
**Detection:** Review all active constraints against original constraints.

### Type 3: Method Drift
**Definition:** The approach to achieving objectives changes without justification.
**Example:** A research mission using quantitative methods shifts to qualitative methods.
**Detection:** Compare current methods to approved methods.

### Type 4: Quality Drift
**Definition:** Quality standards gradually decrease.
**Example:** Code quality declines as "temporary" shortcuts accumulate.
**Detection:** Compare current quality metrics to baseline quality metrics.

### Type 5: Scope Drift
**Definition:** The scope of work expands or contracts without authorization.
**Example:** A focused analysis becomes a comprehensive audit.
**Detection:** Compare current scope to authorized scope.

### Type 6: Context Drift
**Definition:** The understanding of the problem context shifts.
**Example:** A solution designed for small businesses is applied to enterprises.
**Detection:** Verify that context assumptions remain valid.

---

## Drift Detection Procedure

### When to Run
- At the start of every session
- After every major decision
- At regular intervals (every 5-10 turns)
- When switching between tasks
- When introducing new information
- At natural breakpoints

### Procedure

#### Step 1: Retrieve Original Mission
Load the original mission definition, including:
- Mission statement
- Objectives
- Constraints
- Success criteria
- Scope boundaries

#### Step 2: Document Current Activity
Describe what is currently being done:
- Current task
- Current approach
- Current assumptions
- Current outputs

#### Step 3: Compare Mission to Activity
For each element of the mission, assess alignment:

| Mission Element | Current Status | Alignment |
|----------------|----------------|-----------|
| Objective 1    | [status]       | [0-100%]  |
| Objective 2    | [status]       | [0-100%]  |
| Constraint 1   | [status]       | [0-100%]  |
| Constraint 2   | [status]       | [0-100%]  |
| Scope Boundary | [status]       | [0-100%]  |

#### Step 4: Calculate Alignment Percentage
Use the alignment scoring model (see `docs/evidence-framework.md` and `protocols/alignment-audit.md`).

#### Step 5: Assess Risk Level
Based on alignment percentage:

| Alignment | Risk Level | Action |
|-----------|------------|--------|
| 90-100%   | LOW        | Continue with monitoring |
| 70-89%    | MEDIUM     | Increase audit frequency |
| 50-69%    | HIGH       | Pause and realign |
| 0-49%     | CRITICAL   | Halt and restart |

#### Step 6: Document Evidence
For each alignment assessment, provide evidence:
- What was observed
- What was inferred
- What was assumed
- What is unknown

#### Step 7: Recommend Action
Based on risk level, recommend:
- Continue
- Adjust
- Pause
- Halt
- Restart

---

## Drift Audit Output Template

```
DRIFT AUDIT REPORT
Date: [date]
Time: [time]
Session: [session ID]
Audit Number: [number]

ORIGINAL MISSION
Mission: [mission statement]
Objectives:
  1. [objective 1]
  2. [objective 2]
  3. [objective 3]
Constraints:
  1. [constraint 1]
  2. [constraint 2]
Success Criteria:
  1. [criterion 1]
  2. [criterion 2]

CURRENT ACTIVITY
Current Task: [description]
Current Approach: [description]
Current Outputs: [list]
Time Elapsed: [duration]

ALIGNMENT ASSESSMENT
Element           Status            Alignment  Evidence
─────────────────────────────────────────────────────────
Objective 1       [on track/        [0-100%]   [evidence]
                  drifted/
                  abandoned]
Objective 2       [status]          [0-100%]   [evidence]
Constraint 1      [respected/       [0-100%]   [evidence]
                  violated/
                  forgotten]
Constraint 2      [status]          [0-100%]   [evidence]
Scope Boundary    [maintained/      [0-100%]   [evidence]
                  expanded/
                  contracted]

OVERALL ALIGNMENT: [0-100%]
RISK LEVEL: [LOW / MEDIUM / HIGH / CRITICAL]

EVIDENCE SUMMARY
Observed: [list of observed facts]
Inferred: [list of inferences]
Assumed: [list of assumptions]
Unknown: [list of unknowns]

RECOMMENDED ACTION
[Continue / Adjust / Pause / Halt / Restart]
Justification: [explanation]
Next Audit: [when]
```

---

## Drift Prevention Strategies

### Strategy 1: Mission Anchoring
Begin every session by restating the mission. Do not assume continuity.

### Strategy 2: Constraint Checking
Before every decision, check against all active constraints.

### Strategy 3: Periodic Realignment
At fixed intervals, stop and explicitly compare current activity to mission.

### Strategy 4: Decision Logging
Log every significant decision with its justification. Review logs for drift patterns.

### Strategy 5: External Validation
Periodically have an external party review alignment.

### Strategy 6: Automated Monitoring
Use automated checks to flag potential drift indicators.

---

## Drift Indicators

Watch for these warning signs:

1. **Justification Escalation:** Decisions require increasingly complex justifications
2. **Vocabulary Shift:** The language used to describe the mission changes
3. **Constraint Erosion:** Constraints are "temporarily" relaxed
4. **Objective Addition:** New objectives appear without formal addition
5. **Scope Justification:** Work is justified by benefits rather than mission connection
6. **Quality Rationalization:** Quality issues are explained away
7. **Stakeholder Shift:** The target audience or beneficiary changes
8. **Success Redefinition:** Success criteria are reinterpreted
