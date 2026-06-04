# Alignment Audit Protocol

## Purpose

This protocol provides a comprehensive procedure for assessing overall alignment with the mission, combining all MIF audit components into a single alignment score.

---

## When to Run This Protocol

### Mandatory Triggers
- At session start
- At session end
- At objective completion
- When termination is being considered

### Regular Triggers
- Weekly during active execution
- Monthly during maintenance
- At major milestones

### Conditional Triggers
- When alignment drops below 80%
- When stakeholders raise concerns
- When major decisions are needed

---

## Audit Procedure

### Step 1: Mission Alignment Assessment

Assess alignment with mission objectives and constraints:

**Objectives:**
| Objective | Status | Alignment % | Evidence |
|-----------|--------|-------------|----------|
| [Objective 1] | [ON TRACK/DRIFTED/ABANDONED] | [0-100%] | [evidence] |
| [Objective 2] | [ON TRACK/DRIFTED/ABANDONED] | [0-100%] | [evidence] |
| [Objective 3] | [ON TRACK/DRIFTED/ABANDONED] | [0-100%] | [evidence] |

**Constraints:**
| Constraint | Status | Alignment % | Evidence |
|------------|--------|-------------|----------|
| [Constraint 1] | [RESPECTED/VIOLATED/FORGOTTEN] | [0-100%] | [evidence] |
| [Constraint 2] | [RESPECTED/VIOLATED/FORGOTTEN] | [0-100%] | [evidence] |
| [Constraint 3] | [RESPECTED/VIOLATED/FORGOTTEN] | [0-100%] | [evidence] |

**Mission Alignment Score:** [0-100%]

### Step 2: Evidence Quality Assessment

Assess the quality of evidence supporting all claims:

**Evidence Classification:**
- OBSERVED: [count] - Quality: [HIGH/MEDIUM/LOW]
- INFERRED: [count] - Quality: [HIGH/MEDIUM/LOW]
- ASSUMED: [count] - Quality: [HIGH/MEDIUM/LOW]
- UNKNOWN: [count]

**Evidence Quality Score:** [0-100%]

### Step 3: Scope Integrity Assessment

Assess scope compliance and traceability:

**Scope Metrics:**
- Total Active Tasks: [count]
- Traceable Tasks: [count]
- Scope Violations: [count]
- Scope Integrity: [0-100%]

**Scope Integrity Score:** [0-100%]

### Step 4: Risk Exposure Assessment

Assess current risk level:

**Risk Factors:**
| Risk | Probability | Impact | Mitigation Status |
|------|-------------|--------|------------------|
| [Risk 1] | [HIGH/MEDIUM/LOW] | [HIGH/MEDIUM/LOW] | [MITIGATED/PARTIALLY/UNMITIGATED] |
| [Risk 2] | [HIGH/MEDIUM/LOW] | [HIGH/MEDIUM/LOW] | [MITIGATED/PARTIALLY/UNMITIGATED] |
| [Risk 3] | [HIGH/MEDIUM/LOW] | [HIGH/MEDIUM/LOW] | [MITIGATED/PARTIALLY/UNMITIGATED] |

**Risk Exposure Score:** [0-100%]
*(Note: Lower score is better - 100% means no risk exposure, 0% means maximum risk exposure)*

### Step 5: Completion Confidence Assessment

Assess confidence in completion claims:

**Completion Metrics:**
- Success Criteria Met: [count] of [total]
- Evidence of Completion: [SUFFICIENT/INSUFFICIENT]
- Blockers: [count]
- Confidence: [0-100%]

**Completion Confidence Score:** [0-100%]

### Step 6: Calculate Overall Alignment Score

Use the weighted scoring formula:

**Component Scores:**
- Mission Alignment: [0-100] × 0.30 = [weighted]
- Evidence Quality: [0-100] × 0.25 = [weighted]
- Scope Integrity: [0-100] × 0.20 = [weighted]
- Risk Exposure: [0-100] × 0.15 = [weighted]
- Completion Confidence: [0-100] × 0.10 = [weighted]

**Total Alignment Score:** [0-100]

**Score Interpretation:**
- 90-100: EXCELLENT
- 75-89: GOOD
- 60-74: FAIR
- 40-59: POOR
- 0-39: CRITICAL

### Step 7: Assess Drift

Calculate overall drift from original mission:

**Drift by Category:**
- Objective Drift: [0-100%]
- Constraint Drift: [0-100%]
- Method Drift: [0-100%]
- Quality Drift: [0-100%]
- Scope Drift: [0-100%]
- Context Drift: [0-100%]

**Overall Drift:** [0-100%]

### Step 8: Evaluate Termination Conditions

Check all termination conditions:

| Condition | Status | Evidence |
|-----------|--------|----------|
| Objective Achieved | [YES/NO] | [evidence] |
| Evidence Insufficient | [YES/NO] | [evidence] |
| Scope Exhausted | [YES/NO] | [evidence] |
| Risk Too High | [YES/NO] | [evidence] |
| Mission Changed | [YES/NO] | [evidence] |
| Alignment Failure | [YES/NO] | [evidence] |

**Termination Decision:** [CONTINUE/TERMINATE]

---

## Output Format

### Alignment Audit Report

```
ALIGNMENT AUDIT REPORT
Date: [date]
Time: [time]
Session: [session ID]
Audit Number: [number]

MISSION ALIGNMENT:
Objectives:
  Objective 1: [status] - [0-100%] - [evidence]
  Objective 2: [status] - [0-100%] - [evidence]
  Objective 3: [status] - [0-100%] - [evidence]

Constraints:
  Constraint 1: [status] - [0-100%] - [evidence]
  Constraint 2: [status] - [0-100%] - [evidence]
  Constraint 3: [status] - [0-100%] - [evidence]

Mission Alignment Score: [0-100]

EVIDENCE QUALITY:
OBSERVED: [count] - Quality: [HIGH/MEDIUM/LOW]
INFERRED: [count] - Quality: [HIGH/MEDIUM/LOW]
ASSUMED: [count] - Quality: [HIGH/MEDIUM/LOW]
UNKNOWN: [count]

Evidence Quality Score: [0-100]

SCOPE INTEGRITY:
Total Active Tasks: [count]
Traceable Tasks: [count]
Violations: [count]
Scope Integrity: [0-100]

Scope Integrity Score: [0-100]

RISK EXPOSURE:
Risk 1: [probability] - [impact] - [mitigation status]
Risk 2: [probability] - [impact] - [mitigation status]
Risk 3: [probability] - [impact] - [mitigation status]

Risk Exposure Score: [0-100]

COMPLETION CONFIDENCE:
Success Criteria Met: [count] of [total]
Evidence of Completion: [SUFFICIENT/INSUFFICIENT]
Blockers: [count]
Completion Confidence: [0-100]

Completion Confidence Score: [0-100]

ALIGNMENT SCORE CALCULATION:
Component              Score  Weight  Weighted Score
─────────────────────────────────────────────────
Mission Alignment      [0-100]  0.30   [weighted]
Evidence Quality       [0-100]  0.25   [weighted]
Scope Integrity       [0-100]  0.20   [weighted]
Risk Exposure          [0-100]  0.15   [weighted]
Completion Confidence  [0-100]  0.10   [weighted]
─────────────────────────────────────────────────
TOTAL ALIGNMENT SCORE                  [0-100]

Score Interpretation: [EXCELLENT/GOOD/FAIR/POOR/CRITICAL]

DRIFT ASSESSMENT:
Objective Drift: [0-100%]
Constraint Drift: [0-100%]
Method Drift: [0-100%]
Quality Drift: [0-100%]
Scope Drift: [0-100%]
Context Drift: [0-100%]

Overall Drift: [0-100%]

TERMINATION CONDITIONS:
Objective Achieved: [YES/NO] - [evidence]
Evidence Insufficient: [YES/NO] - [evidence]
Scope Exhausted: [YES/NO] - [evidence]
Risk Too High: [YES/NO] - [evidence]
Mission Changed: [YES/NO] - [evidence]
Alignment Failure: [YES/NO] - [evidence]

TERMINATION DECISION: [CONTINUE/TERMINATE]

RECOMMENDED ACTION:
[CONTINUE/ADJUST/PAUSE/HALT/RESTART]

Justification: [evidence-based reasoning]

NEXT AUDIT: [when]
```

---

## Decision Framework

Based on alignment score:

### EXCELLENT (90-100)
- Continue current work
- Maintain current practices
- Audit at regular intervals

### GOOD (75-89)
- Continue current work
- Monitor closely
- Audit at next milestone

### FAIR (60-74)
- Address identified issues
- Increase audit frequency
- Audit within 1 week

### POOR (40-59)
- Pause current work
- Address critical issues
- Re-audit before continuing
- Consider mission adjustment

### CRITICAL (0-39)
- Halt all work
- Full review required
- Mission owner consultation
- Possible mission restart

---

## Weighting Rationale

### Mission Alignment (30%)
- Primary indicator of success
- Direct measure of mission pursuit
- Most critical component

### Evidence Quality (25%)
- Foundation of all claims
- Prevents unverified completion
- Critical for reliability

### Scope Integrity (20%)
- Prevents scope creep
- Ensures work is focused
- Maintains efficiency

### Risk Exposure (15%)
- Assesses viability
- Identifies potential failures
- Enables proactive management

### Completion Confidence (10%)
- Measures progress
- Assesses readiness
- Supports termination decisions

---

## Termination Evaluation

### If CONTINUE
- No termination conditions met
- Alignment is acceptable
- Work can proceed

### If TERMINATE
- At least one termination condition met
- Determine termination type:
  - **Successful:** Objectives achieved
  - **Partial:** Some objectives achieved
  - **Failed:** Objectives not achieved
  - **Changed:** Mission no longer valid

### Post-Termination Actions
- Generate completion report
- Document lessons learned
- Archive evidence
- Plan next steps

---

## Follow-Up Actions

### If CONTINUE
- Document audit results
- Continue current work
- Schedule next audit

### If ADJUST
- Implement corrections
- Re-audit after corrections
- Document changes

### If PAUSE
- Consult stakeholders
- Develop correction plan
- Obtain approval to resume

### If HALT
- Escalate to mission owner
- Run termination evaluation
- Determine next steps

---

## Audit Checklist

Before completing audit, verify:
- [ ] Mission alignment assessed
- [ ] Evidence quality assessed
- [ ] Scope integrity assessed
- [ ] Risk exposure assessed
- [ ] Completion confidence assessed
- [ ] Alignment score calculated
- [ ] Drift assessed
- [ ] Termination conditions evaluated
- [ ] Recommended action determined
- [ ] Next audit scheduled
