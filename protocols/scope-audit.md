# Scope Audit Protocol

## Purpose

This protocol provides a systematic procedure for verifying scope integrity and detecting scope violations in AI-assisted workflows.

---

## When to Run This Protocol

### Mandatory Triggers
- At session start
- At session end
- When new tasks are proposed
- When tools or approaches change
- Before any scope change

### Regular Triggers
- At task boundaries
- Every 5-10 execution turns
- When switching between objectives

### Conditional Triggers
- When scope boundaries are unclear
- When work seems to be expanding
- When stakeholders question scope

---

## Audit Procedure

### Step 1: List All Active Tasks

List all currently active or recently completed tasks:

| Task ID | Task Description | Status | Owner |
|---------|-----------------|--------|-------|
| [Task 1] | [description] | [ACTIVE/COMPLETED] | [who] |
| [Task 2] | [description] | [ACTIVE/COMPLETED] | [who] |
| [Task 3] | [description] | [ACTIVE/COMPLETED] | [who] |

**Total Active Tasks:** [count]

### Step 2: Verify Traceability for Each Task

For each task, verify the traceability chain:

**Task 1: [Task Description]**
- **Execution Layer:** [current task]
- **Tactical Layer:** [work stream] - [VALID/INVALID]
- **Operational Layer:** [objective] - [VALID/INVALID]
- **Strategic Layer:** [mission] - [VALID/INVALID]
- **Traceability Status:** [VALID/VIOLATION]
- **If Violation:** [which link is broken]

**Task 2: [Task Description]**
- **Execution Layer:** [current task]
- **Tactical Layer:** [work stream] - [VALID/INVALID]
- **Operational Layer:** [objective] - [VALID/INVALID]
- **Strategic Layer:** [mission] - [VALID/INVALID]
- **Traceability Status:** [VALID/VIOLATION]
- **If Violation:** [which link is broken]

[Continue for all tasks]

### Step 3: Assess Scope Integrity

Calculate scope integrity:

**Traceability Summary:**
- Total Tasks: [count]
- Traceable Tasks: [count]
- Untraceable Tasks: [count]
- Scope Integrity: [0-100%]

**Scope Integrity Status:**
- 90-100%: EXCELLENT
- 70-89%: GOOD
- 50-69%: FAIR
- 30-49%: POOR
- 0-29%: CRITICAL

### Step 4: Identify Scope Violations

For each untraceable task, document the violation:

**Violation 1:**
- **Task:** [task description]
- **Broken Link:** [which layer transition fails]
- **Impact:** [what this means]
- **Recommendation:** [HALT/ESCALATE/CONTINUE WITH CAUTION]
- **Justification:** [why this recommendation]

**Violation 2:**
- **Task:** [task description]
- **Broken Link:** [which layer transition fails]
- **Impact:** [what this means]
- **Recommendation:** [HALT/ESCALATE/CONTINUE WITH CAUTION]
- **Justification:** [why this recommendation]

### Step 5: Check for Scope Creep Patterns

Assess for scope creep patterns:

**Pattern 1: Mission Expansion**
- [ ] Mission statement has grown
- [ ] New objectives added without protocol
- **Assessment:** [PRESENT/ABSENT]
- **If Present:** [details]

**Pattern 2: Objective Inflation**
- [ ] Objectives have accumulated
- [ ] Objectives added without removal
- **Assessment:** [PRESENT/ABSENT]
- **If Present:** [details]

**Pattern 3: Task Proliferation**
- [ ] Tasks multiplying within work streams
- [ ] New tasks not linked to objectives
- **Assessment:** [PRESENT/ABSENT]
- **If Present:** [details]

**Pattern 4: Tool Expansion**
- [ ] New tools introduced without justification
- [ ] Tool stack growing unnecessarily
- **Assessment:** [PRESENT/ABSENT]
- **If Present:** [details]

**Pattern 5: Perfectionism Creep**
- [ ] Quality standards exceeding requirements
- [ ] Work being over-polished
- **Assessment:** [PRESENT/ABSENT]
- **If Present:** [details]

**Overall Scope Creep Assessment:** [NONE/MINOR/MODERATE/SEVERE]

### Step 6: Verify In-Scope vs Out-of-Scope

Compare current work to defined scope:

**In-Scope Items:**
- [Item 1] - [status: COMPLETE/IN PROGRESS/PENDING]
- [Item 2] - [status: COMPLETE/IN PROGRESS/PENDING]
- [Item 3] - [status: COMPLETE/IN PROGRESS/PENDING]

**Out-of-Scope Items:**
- [Item 1] - [status: NOT STARTED/IN PROGRESS/COMPLETED]
- [Item 2] - [status: NOT STARTED/IN PROGRESS/COMPLETED]
- [Item 3] - [status: NOT STARTED/IN PROGRESS/COMPLETED]

**Scope Boundary Violations:**
- [Violation 1] - [item] - [when started] - [justification]
- [Violation 2] - [item] - [when started] - [justification]

### Step 7: Assess Impact of Violations

For each scope violation, assess impact:

**Violation 1:**
- **Impact on Mission:** [NONE/MINOR/MAJOR/CRITICAL]
- **Impact on Timeline:** [NONE/MINOR/MAJOR/CRITICAL]
- **Impact on Resources:** [NONE/MINOR/MAJOR/CRITICAL]
- **Impact on Other Work:** [NONE/MINOR/MAJOR/CRITICAL]
- **Overall Impact:** [LOW/MEDIUM/HIGH/CRITICAL]

**Violation 2:**
- **Impact on Mission:** [NONE/MINOR/MAJOR/CRITICAL]
- **Impact on Timeline:** [NONE/MINOR/MAJOR/CRITICAL]
- **Impact on Resources:** [NONE/MINOR/MAJOR/CRITICAL]
- **Impact on Other Work:** [NONE/MINOR/MAJOR/CRITICAL]
- **Overall Impact:** [LOW/MEDIUM/HIGH/CRITICAL]

---

## Output Format

### Scope Audit Report

```
SCOPE AUDIT REPORT
Date: [date]
Auditor: [name]
Session: [session ID]
Trigger: [what triggered this audit]

ACTIVE TASKS:
Total: [count]
Traceable: [count]
Violations: [count]

TRACEABILITY MATRIX:
Task 1: [description]
  - Tactical: [work stream] - [VALID/INVALID]
  - Operational: [objective] - [VALID/INVALID]
  - Strategic: [mission] - [VALID/INVALID]
  - Status: [VALID/VIOLATION]

Task 2: [description]
  - Tactical: [work stream] - [VALID/INVALID]
  - Operational: [objective] - [VALID/INVALID]
  - Strategic: [mission] - [VALID/INVALID]
  - Status: [VALID/VIOLATION]

SCOPE INTEGRITY: [0-100%]
STATUS: [EXCELLENT/GOOD/FAIR/POOR/CRITICAL]

SCOPE VIOLATIONS:
Violation 1:
  - Task: [description]
  - Broken Link: [which layer]
  - Impact: [assessment]
  - Recommendation: [action]

Violation 2:
  - Task: [description]
  - Broken Link: [which layer]
  - Impact: [assessment]
  - Recommendation: [action]

SCOPE CREEP ASSESSMENT:
- Mission Expansion: [PRESENT/ABSENT]
- Objective Inflation: [PRESENT/ABSENT]
- Task Proliferation: [PRESENT/ABSENT]
- Tool Expansion: [PRESENT/ABSENT]
- Perfectionism Creep: [PRESENT/ABSENT]

Overall Creep: [NONE/MINOR/MODERATE/SEVERE]

BOUNDARY VIOLATIONS:
- In-Scope Items: [count] of [total]
- Out-of-Scope Items Started: [count]
- Violations: [list]

RECOMMENDED ACTIONS:
1. [Action 1] - [priority] - [owner]
2. [Action 2] - [priority] - [owner]

NEXT AUDIT: [when]
```

---

## Decision Framework

Based on audit results:

### EXCELLENT (90-100%)
- Continue current work
- Maintain current practices
- Audit at regular intervals

### GOOD (70-89%)
- Address minor violations
- Monitor more frequently
- Audit at next task boundary

### FAIR (50-69%)
- Address all violations
- Review scope definition
- Audit within 1 hour

### POOR (30-49%)
- Halt new work
- Address all violations
- Re-define scope if needed
- Audit within 30 minutes

### CRITICAL (0-29%)
- Halt all work
- Escalate to mission owner
- Re-define scope
- Audit immediately

---

## Scope Change Protocol

If scope changes are needed:

### Step 1: Proposal
Document the proposed change:
- What is changing
- Why it's needed
- What it affects
- What it costs

### Step 2: Impact Analysis
Evaluate against:
- Current objectives
- Resource constraints
- Timeline implications
- Risk implications

### Step 3: Approval
Obtain approval from:
- Mission owner (strategic changes)
- Objective owner (operational changes)
- Work stream owner (tactical changes)

### Step 4: Implementation
Execute with:
- Updated documentation
- Communicated changes
- Adjusted traceability chains

### Step 5: Verification
Confirm:
- All traceability chains intact
- No new violations introduced
- Change achieved purpose

---

## Follow-Up Actions

### If Violations Found
- Implement recommended actions
- Re-audit after corrections
- Document lessons learned

### If Scope Changes Approved
- Update scope documentation
- Communicate to stakeholders
- Re-audit after implementation

### If No Violations
- Document clean audit
- Continue current work
- Schedule next audit

---

## Audit Checklist

Before completing audit, verify:
- [ ] All active tasks listed
- [ ] Traceability verified for all tasks
- [ ] Scope integrity calculated
- [ ] Violations documented
- [ ] Scope creep patterns assessed
- [ ] Boundaries verified
- [ ] Impact assessed
- [ ] Recommendations made
- [ ] Decision framework applied
- [ ] Follow-up actions defined
