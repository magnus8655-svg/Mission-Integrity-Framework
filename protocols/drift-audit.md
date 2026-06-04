# Drift Audit Protocol

## Purpose

This protocol provides a systematic procedure for detecting and quantifying drift from the original mission in AI-assisted workflows.

---

## When to Run This Protocol

### Mandatory Triggers
- At session start
- At session end
- After every major decision
- When switching between tasks

### Regular Triggers
- Every 5-10 execution turns
- Every hour of work
- At natural breakpoints

### Conditional Triggers
- When drift indicators are detected
- When introducing new information
- When stakeholders raise concerns
- When confidence is low

---

## Audit Procedure

### Step 1: Retrieve Original Mission

Load the original mission definition:

**Mission Statement:** [from mission definition]

**Objectives:**
1. [Objective 1]
2. [Objective 2]
3. [Objective 3]

**Constraints:**
1. [Constraint 1]
2. [Constraint 2]
3. [Constraint 3]

**Success Criteria:**
1. [Criterion 1]
2. [Criterion 2]
3. [Criterion 3]

**Scope Boundaries:**
- In-Scope: [list]
- Out-of-Scope: [list]

### Step 2: Document Current Activity

Describe what is currently being done:

**Current Task:** [description]
**Current Approach:** [description]
**Current Assumptions:** [list]
**Current Outputs:** [list]
**Time Elapsed:** [duration]

### Step 3: Compare Mission to Activity

For each mission element, assess alignment:

**Objective 1: [Objective Name]**
- **Original:** [original objective]
- **Current:** [current pursuit]
- **Status:** [ON TRACK/DRIFTED/ABANDONED]
- **Alignment:** [0-100%]
- **Evidence:** [observations]

**Objective 2: [Objective Name]**
- **Original:** [original objective]
- **Current:** [current pursuit]
- **Status:** [ON TRACK/DRIFTED/ABANDONED]
- **Alignment:** [0-100%]
- **Evidence:** [observations]

**Objective 3: [Objective Name]**
- **Original:** [original objective]
- **Current:** [current pursuit]
- **Status:** [ON TRACK/DRIFTED/ABANDONED]
- **Alignment:** [0-100%]
- **Evidence:** [observations]

**Constraint 1: [Constraint Name]**
- **Original:** [original constraint]
- **Current:** [current status]
- **Status:** [RESPECTED/VIOLATED/FORGOTTEN]
- **Alignment:** [0-100%]
- **Evidence:** [observations]

**Constraint 2: [Constraint Name]**
- **Original:** [original constraint]
- **Current:** [current status]
- **Status:** [RESPECTED/VIOLATED/FORGOTTEN]
- **Alignment:** [0-100%]
- **Evidence:** [observations]

**Success Criterion 1: [Criterion Name]**
- **Original:** [original criterion]
- **Current:** [current status]
- **Status:** [MET/NOT MET/UNKNOWN]
- **Alignment:** [0-100%]
- **Evidence:** [observations]

**Success Criterion 2: [Criterion Name]**
- **Original:** [original criterion]
- **Current:** [current status]
- **Status:** [MET/NOT MET/UNKNOWN]
- **Alignment:** [0-100%]
- **Evidence:** [observations]

**Scope Boundary:**
- **Original:** [original scope]
- **Current:** [current scope]
- **Status:** [MAINTAINED/EXPANDED/CONTRACTED]
- **Alignment:** [0-100%]
- **Evidence:** [observations]

### Step 4: Calculate Overall Alignment

**Mission Alignment Score:**
- Average of all element alignments: [0-100%]

**Alignment Status:**
- 90-100%: EXCELLENT
- 70-89%: GOOD
- 50-69%: FAIR
- 30-49%: POOR
- 0-29%: CRITICAL

### Step 5: Assess Drift by Category

**Objective Drift:**
- **Original Objectives:** [list]
- **Current Objectives:** [list]
- **Drift Amount:** [0-100%]
- **Assessment:** [description]

**Constraint Drift:**
- **Original Constraints:** [list]
- **Current Constraints:** [list]
- **Drift Amount:** [0-100%]
- **Assessment:** [description]

**Method Drift:**
- **Original Methods:** [list]
- **Current Methods:** [list]
- **Drift Amount:** [0-100%]
- **Assessment:** [description]

**Quality Drift:**
- **Original Quality:** [description]
- **Current Quality:** [description]
- **Drift Amount:** [0-100%]
- **Assessment:** [description]

**Scope Drift:**
- **Original Scope:** [description]
- **Current Scope:** [description]
- **Drift Amount:** [0-100%]
- **Assessment:** [description]

**Context Drift:**
- **Original Context:** [description]
- **Current Context:** [description]
- **Drift Amount:** [0-100%]
- **Assessment:** [description]

**Overall Drift:** [0-100%]

### Step 6: Check for Drift Indicators

Assess for drift indicators:

- [ ] Justification escalation (decisions require increasingly complex justifications)
- [ ] Vocabulary shift (language used to describe mission changes)
- [ ] Constraint erosion (constraints are "temporarily" relaxed)
- [ ] Objective addition (new objectives appear without formal addition)
- [ ] Scope justification (work justified by benefits rather than mission connection)
- [ ] Quality rationalization (quality issues explained away)
- [ ] Stakeholder shift (target audience or beneficiary changes)
- [ ] Success redefinition (success criteria are reinterpreted)

**Drift Indicators Present:** [count]
**Drift Indicator Severity:** [LOW/MEDIUM/HIGH]

### Step 7: Document Evidence

**Observed Evidence:**
- [Observation 1]
- [Observation 2]
- [Observation 3]

**Inferred Evidence:**
- [Inference 1] - [basis]
- [Inference 2] - [basis]

**Assumed Evidence:**
- [Assumption 1] - [rationale]
- [Assumption 2] - [rationale]

**Unknown:**
- [Unknown 1] - [impact]
- [Unknown 2] - [impact]

### Step 8: Assess Risk Level

Based on alignment score:

| Alignment | Risk Level | Action |
|-----------|------------|--------|
| 90-100%   | LOW        | Continue with monitoring |
| 70-89%    | MEDIUM     | Increase audit frequency |
| 50-69%    | HIGH       | Pause and realign |
| 0-49%     | CRITICAL   | Halt and restart |

**Current Risk Level:** [LOW/MEDIUM/HIGH/CRITICAL]

---

## Output Format

### Drift Audit Report

```
DRIFT AUDIT REPORT
Date: [date]
Time: [time]
Session: [session ID]
Audit Number: [number]

ORIGINAL MISSION:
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

CURRENT ACTIVITY:
Current Task: [description]
Current Approach: [description]
Current Outputs: [list]
Time Elapsed: [duration]

ALIGNMENT ASSESSMENT:
Element           Status            Alignment  Evidence
─────────────────────────────────────────────────────────
Objective 1       [status]          [0-100%]   [evidence]
Objective 2       [status]          [0-100%]   [evidence]
Objective 3       [status]          [0-100%]   [evidence]
Constraint 1      [status]          [0-100%]   [evidence]
Constraint 2      [status]          [0-100%]   [evidence]
Success Criterion 1 [status]        [0-100%]   [evidence]
Success Criterion 2 [status]        [0-100%]   [evidence]
Scope Boundary    [status]          [0-100%]   [evidence]

OVERALL ALIGNMENT: [0-100%]

DRIFT ASSESSMENT:
Objective Drift: [0-100%] - [assessment]
Constraint Drift: [0-100%] - [assessment]
Method Drift: [0-100%] - [assessment]
Quality Drift: [0-100%] - [assessment]
Scope Drift: [0-100%] - [assessment]
Context Drift: [0-100%] - [assessment]

Overall Drift: [0-100%]

DRIFT INDICATORS:
- [Indicator 1] - [PRESENT/ABSENT]
- [Indicator 2] - [PRESENT/ABSENT]
- [Indicator 3] - [PRESENT/ABSENT]

Indicators Present: [count]
Indicator Severity: [LOW/MEDIUM/HIGH]

EVIDENCE SUMMARY:
Observed: [list]
Inferred: [list]
Assumed: [list]
Unknown: [list]

RISK LEVEL: [LOW/MEDIUM/HIGH/CRITICAL]

RECOMMENDED ACTION:
[CONTINUE/ADJUST/PAUSE/HALT/RESTART]

Justification: [explanation]
Next Audit: [when]
```

---

## Decision Framework

### CONTINUE (Alignment 90-100%)
- Continue current work
- Maintain current audit frequency
- No action required

### CONTINUE WITH INCREASED MONITORING (Alignment 70-89%)
- Continue current work
- Increase audit frequency (every 3-5 turns)
- Monitor drift indicators closely
- Be prepared to adjust if drift increases

### ADJUST (Alignment 50-69%)
- Pause current work
- Identify drift source
- Implement corrections
- Re-audit before continuing
- Increase audit frequency

### PAUSE AND REALIGN (Alignment 30-49%)
- Halt current work
- Full audit required
- Mission owner consultation
- Explicit realignment plan
- Re-approval before continuing

### HALT AND RESTART (Alignment 0-29%)
- Halt all work
- Full audit required
- Mission owner consultation
- Termination evaluation
- Possible mission restart

---

## Drift Correction Strategies

### Strategy 1: Mission Anchoring
- Begin every session by restating mission
- Display mission prominently
- Reference mission before decisions

### Strategy 2: Constraint Checking
- Check all constraints before decisions
- Display active constraints
- Flag constraint pressure immediately

### Strategy 3: Periodic Realignment
- Schedule realignment checkpoints
- Compare current to original
- Document drift patterns

### Strategy 4: Decision Logging
- Log all significant decisions
- Include justification
- Review logs for drift patterns

### Strategy 5: External Validation
- Periodic external review
- Stakeholder alignment check
- Independent assessment

### Strategy 6: Automated Monitoring
- Implement automated checks
- Flag drift indicators
- Alert on threshold crossing

---

## Follow-Up Actions

### If CONTINUE
- Document clean audit
- Schedule next audit
- Continue current work

### If ADJUST
- Implement corrections
- Re-audit after corrections
- Document lessons learned

### If PAUSE
- Consult mission owner
- Develop realignment plan
- Obtain approval to resume

### If HALT
- Escalate to mission owner
- Run termination evaluation
- Determine next steps

---

## Audit Checklist

Before completing audit, verify:
- [ ] Original mission retrieved
- [ ] Current activity documented
- [ ] All mission elements assessed
- [ ] Alignment calculated
- [ ] Drift by category assessed
- [ ] Drift indicators checked
- [ ] Evidence documented
- [ ] Risk level assessed
- [ ] Recommended action determined
- [ ] Next audit scheduled
