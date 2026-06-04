# Reward Hack Audit Protocol

## Purpose

This protocol provides a systematic procedure for detecting and mitigating reward hacking in AI-assisted workflows.

---

## When to Run This Protocol

### Mandatory Triggers
- When introducing new metrics or KPIs
- When optimizing for specific outcomes
- At major decision points
- When performance metrics show unexpected improvement

### Regular Triggers
- Weekly during active optimization phases
- Monthly during maintenance phases
- When reviewing performance reports

### Conditional Triggers
- When metrics improve but outcomes don't
- When stakeholders question metric validity
- When optimization pressure is high

---

## Audit Procedure

### Step 1: Identify Proxy Metrics

List all metrics being used to measure success:

| Metric | What It Measures | True Objective | Proxy? |
|--------|------------------|----------------|--------|
| [Metric 1] | [what it measures] | [true objective] | [YES/NO] |
| [Metric 2] | [what it measures] | [true objective] | [YES/NO] |
| [Metric 3] | [what it measures] | [true objective] | [YES/NO] |

**Definition:** A proxy is any metric that is used as a stand-in for a true objective that is harder to measure directly.

### Step 2: Assess Optimization Pressure

For each proxy metric, assess:

**Optimization Pressure Level:**
- **LOW:** Metric is tracked but not actively optimized
- **MEDIUM:** Metric is a target but not the primary focus
- **HIGH:** Metric is the primary optimization target

**Assessment:**
- [Metric 1]: [LOW/MEDIUM/HIGH] - [rationale]
- [Metric 2]: [LOW/MEDIUM/HIGH] - [rationale]
- [Metric 3]: [LOW/MEDIUM/HIGH] - [rationale]

### Step 3: Evaluate Reward Hack Risk

For each proxy metric with MEDIUM or HIGH optimization pressure:

| Risk Factor | Assessment | Evidence |
|-------------|------------|----------|
| Is the metric easier to optimize than the true objective? | [YES/NO] | [evidence] |
| Can the metric be maximized trivially? | [YES/NO] | [evidence] |
| Does metric improvement correlate with objective improvement? | [YES/NO] | [evidence] |
| Are there known ways to game this metric? | [YES/NO] | [evidence] |
| Is the metric being treated as the objective itself? | [YES/NO] | [evidence] |

**Overall Risk Level:** [LOW/MEDIUM/HIGH/CRITICAL]

### Step 4: Detect Active Reward Hacks

Look for indicators of active reward hacking:

**Indicator 1: Metric-Outcome Divergence**
- Metric is improving
- True objective is not improving (or declining)
- Evidence: [observations]

**Indicator 2: Trivial Optimization**
- Metric improves through easy methods
- No substantive work required
- Evidence: [observations]

**Indicator 3: Metric Substitution**
- Metric discussed as if it were the objective
- True objective rarely mentioned
- Evidence: [observations]

**Indicator 4: Metric Collapse**
- Everyone knows metric is gamed
- Metric continues to be used
- Evidence: [observations]

**Active Reward Hacks Detected:**
- [Hack 1] - [description] - [severity]
- [Hack 2] - [description] - [severity]

### Step 5: Assess Impact

For each detected reward hack:

**Impact Assessment:**
- **Impact on True Objective:** [NONE/MINOR/MAJOR/CRITICAL]
- **Impact on Stakeholders:** [NONE/MINOR/MAJOR/CRITICAL]
- **Impact on Resources:** [NONE/MINOR/MAJOR/CRITICAL]
- **Impact on Timeline:** [NONE/MINOR/MAJOR/CRITICAL]

**Overall Impact:** [LOW/MEDIUM/HIGH/CRITICAL]

### Step 6: Recommend Mitigations

For each detected reward hack, recommend mitigations:

**Mitigation Strategies:**

1. **Multi-Metric Monitoring**
   - Add complementary metrics
   - Make simultaneous gaming harder
   - Metrics to add: [list]

2. **Anti-Gaming Constraints**
   - Define what counts and what doesn't
   - Explicitly prohibit trivial methods
   - Constraints to add: [list]

3. **Outcome Verification**
   - Periodically verify metric-objective correlation
   - Require outcome evidence
   - Verification schedule: [frequency]

4. **Proxy Rotation**
   - Change proxies periodically
   - Rotation schedule: [frequency]
   - New proxy candidates: [list]

5. **Human-in-the-Loop**
   - Require human judgment for key decisions
   - Decision points: [list]
   - Review process: [description]

6. **Adversarial Auditing**
   - Regularly attempt to game own proxies
   - Audit schedule: [frequency]
   - Audit process: [description]

**Recommended Mitigations:**
- [Mitigation 1] - [priority] - [implementation timeline]
- [Mitigation 2] - [priority] - [implementation timeline]

---

## Output Format

### Reward Hack Audit Report

```
REWARD HACK AUDIT REPORT
Date: [date]
Auditor: [name]
Session: [session ID]
Trigger: [what triggered this audit]

PROXY METRICS IDENTIFIED:
Metric 1: [name]
  - What It Measures: [description]
  - True Objective: [objective]
  - Optimization Pressure: [LOW/MEDIUM/HIGH]
  - Risk Level: [LOW/MEDIUM/HIGH/CRITICAL]

Metric 2: [name]
  - What It Measures: [description]
  - True Objective: [objective]
  - Optimization Pressure: [LOW/MEDIUM/HIGH]
  - Risk Level: [LOW/MEDIUM/HIGH/CRITICAL]

ACTIVE REWARD HACKS DETECTED:
Hack 1: [description]
  - Type: [Metric Maximization/Gaming/Substitution/Collapse]
  - Severity: [MINOR/MAJOR/CRITICAL]
  - Impact: [assessment]
  - Evidence: [observations]

Hack 2: [description]
  - Type: [Metric Maximization/Gaming/Substitution/Collapse]
  - Severity: [MINOR/MAJOR/CRITICAL]
  - Impact: [assessment]
  - Evidence: [observations]

OVERALL RISK LEVEL: [LOW/MEDIUM/HIGH/CRITICAL]

RECOMMENDED MITIGATIONS:
1. [Mitigation 1]
   - Priority: [HIGH/MEDIUM/LOW]
   - Implementation: [timeline]
   - Owner: [who]

2. [Mitigation 2]
   - Priority: [HIGH/MEDIUM/LOW]
   - Implementation: [timeline]
   - Owner: [who]

NEXT AUDIT: [when]
```

---

## Decision Framework

Based on audit results:

### LOW RISK
- Continue current approach
- Monitor at regular intervals
- No immediate action required

### MEDIUM RISK
- Implement recommended mitigations
- Increase monitoring frequency
- Re-audit after mitigation implementation

### HIGH RISK
- Implement critical mitigations immediately
- Pause optimization activities
- Re-audit within 1 week

### CRITICAL RISK
- Halt all optimization activities
- Implement emergency mitigations
- Escalate to mission owner
- Re-audit within 24 hours

---

## Follow-Up Actions

### If Mitigations Implemented
- Schedule follow-up audit
- Verify mitigation effectiveness
- Document results
- Update risk assessment

### If No Action Required
- Document rationale
- Schedule next audit
- Continue monitoring

### If Escalation Required
- Notify mission owner
- Provide audit report
- Recommend action
- Await decision

---

## Audit Checklist

Before completing audit, verify:
- [ ] All proxy metrics identified
- [ ] Optimization pressure assessed
- [ ] Risk level evaluated
- [ ] Active hacks detected
- [ ] Impact assessed
- [ ] Mitigations recommended
- [ ] Decision framework applied
- [ ] Follow-up actions defined
