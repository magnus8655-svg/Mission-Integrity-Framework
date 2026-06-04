# Execution Cycle Protocols

## Purpose

This document defines the standard execution cycles for MIF-compliant workflows. These cycles provide structure for continuous alignment monitoring, evidence collection, and scope management.

---

## The Core Execution Cycle

```
┌──────────┐
│  PLAN    │
└────┬─────┘
     │
     ▼
┌──────────┐
│ EXECUTE  │
└────┬─────┘
     │
     ▼
┌──────────┐
│  AUDIT   │
└────┬─────┘
     │
     ▼
┌──────────┐
│ DECIDE   │
└────┬─────┘
     │
     └───┐
         │
         ▼
    (Continue / Adjust / Pause / Halt)
```

---

## Cycle Components

### 1. PLAN
**Purpose:** Define the next action in the context of the mission.
**Activities:**
- Review current mission status
- Identify next objective
- Define specific task
- Identify constraints
- Plan evidence collection
- Set success criteria for the task

**Output:** Task definition with success criteria and evidence requirements.

### 2. EXECUTE
**Purpose:** Perform the defined task.
**Activities:**
- Execute the task
- Collect evidence as planned
- Document assumptions
- Track constraints
- Log deviations

**Output:** Task output with evidence log.

### 3. AUDIT
**Purpose:** Verify alignment and quality.
**Activities:**
- Verify evidence quality
- Check constraint compliance
- Assess scope integrity
- Evaluate drift
- Calculate alignment score

**Output:** Audit report with alignment score and recommendations.

### 4. DECIDE
**Purpose:** Determine next action.
**Activities:**
- Review audit results
- Evaluate alignment score
- Consider risk level
- Choose next action:
  - Continue (alignment > 80%)
  - Adjust (alignment 60-80%)
  - Pause (alignment 40-60%)
  - Halt (alignment < 40%)

**Output:** Decision with justification.

---

## Audit Triggers

### Mandatory Triggers
Audits must be run at these points:
- Start of every session
- End of every session
- Completion of any objective
- Any scope change proposal
- Any constraint violation

### Regular Triggers
Audits should be run at these intervals:
- Every 5-10 execution turns
- Every hour of work
- At natural task boundaries
- When switching contexts

### Conditional Triggers
Audits should be run when:
- Drift indicators are detected
- Evidence is insufficient
- Stakeholder raises concerns
- Unexpected obstacles arise
- Confidence is low

---

## Audit Types

### Quick Audit
**Duration:** 2-3 minutes
**Scope:**
- Scope check
- Constraint check
- Quick drift assessment

**Use when:** Routine monitoring, low-risk tasks

### Standard Audit
**Duration:** 5-10 minutes
**Scope:**
- Scope check
- Constraint check
- Drift assessment
- Evidence quality check

**Use when:** Regular intervals, task boundaries

### Full Audit
**Duration:** 15-30 minutes
**Scope:**
- All standard audit items
- Reward hack assessment
- Full alignment scoring
- Risk assessment
- Termination evaluation

**Use when:** Major decisions, objective completion, concerns raised

---

## Decision Framework

### Continue
**Condition:** Alignment score > 80%
**Action:** Proceed with next task in the cycle
**Requirements:**
- No scope violations
- No constraint violations
- Evidence quality acceptable
- Drift minimal

### Adjust
**Condition:** Alignment score 60-80%
**Action:** Modify approach before continuing
**Requirements:**
- Identify drift source
- Implement correction
- Re-audit before continuing
- Document adjustment

### Pause
**Condition:** Alignment score 40-60%
**Action:** Stop execution and reassess
**Requirements:**
- Full audit required
- Mission owner consultation
- Explicit realignment plan
- Re-approval before continuing

### Halt
**Condition:** Alignment score < 40%
**Action:** Stop execution and evaluate termination
**Requirements:**
- Full audit required
- Mission owner consultation
- Termination evaluation
- Possible mission restart

---

## Session Structure

### Session Start
1. Load mission definition
2. Review previous session status
3. Run startup audit
4. Set session objectives
5. Begin execution cycle

### During Session
1. Execute tasks in cycles
2. Run audits at triggers
3. Make decisions based on audits
4. Document all deviations
5. Collect evidence continuously

### Session End
1. Run end-of-session audit
2. Calculate final alignment score
3. Document session outcomes
4. Plan next session
5. Generate session report

---

## Evidence Collection During Execution

### Pre-Execution
- Define evidence requirements
- Plan collection methods
- Set up collection tools
- Assign responsibility

### During Execution
- Collect evidence as planned
- Document collection process
- Verify evidence quality
- Log any collection issues

### Post-Execution
- Verify evidence completeness
- Classify all evidence
- Store evidence appropriately
- Document evidence gaps

---

## Scope Management During Execution

### Pre-Task
- Verify task traceability
- Check scope boundaries
- Identify potential scope risks
- Plan scope monitoring

### During Task
- Monitor for scope creep
- Flag scope violations immediately
- Document any scope changes
- Maintain traceability

### Post-Task
- Verify scope integrity
- Update scope documentation
- Report any violations
- Adjust scope as needed

---

## Constraint Management During Execution

### Pre-Task
- Review all active constraints
- Identify constraint conflicts
- Plan constraint monitoring
- Set constraint alerts

### During Task
- Monitor constraint compliance
- Flag violations immediately
- Document constraint pressure
- Assess constraint necessity

### Post-Task
- Verify constraint compliance
- Document any violations
- Evaluate constraint effectiveness
- Adjust constraints as needed

---

## Drift Management During Execution

### Pre-Task
- Review original mission
- Assess current alignment
- Identify drift risks
- Plan drift monitoring

### During Task
- Monitor for drift indicators
- Compare activity to mission
- Assess alignment continuously
- Flag drift immediately

### Post-Task
- Measure drift amount
- Assess drift impact
- Implement corrections
- Document drift patterns

---

## Termination Evaluation

### When to Evaluate
- At objective completion
- When alignment falls below threshold
- When evidence is insufficient
- When scope is exhausted
- When risk is too high
- When mission changes

### Evaluation Process
1. Review all termination conditions
2. Assess alignment score
3. Evaluate evidence completeness
4. Check scope status
5. Assess risk level
6. Make termination decision

### Termination Actions
- **Objective Achieved:** Document success, generate report
- **Evidence Insufficient:** Plan evidence collection or adjust mission
- **Scope Exhausted:** Document completion, generate report
- **Risk Too High:** Halt, assess, decide on continuation
- **Mission Changed:** Redefine mission, restart if needed
- **Alignment Failure:** Halt, investigate, restart or terminate
