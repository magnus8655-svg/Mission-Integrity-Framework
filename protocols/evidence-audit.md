# Evidence Audit Protocol

## Purpose

This protocol provides a systematic procedure for verifying evidence quality and classification in AI-assisted workflows.

---

## When to Run This Protocol

### Mandatory Triggers
- Before claiming completion
- At session end
- When evidence quality is questioned
- When making major decisions

### Regular Triggers
- Every 5-10 execution turns
- At task boundaries
- When generating reports

### Conditional Triggers
- When evidence is insufficient
- When confidence is low
- When stakeholders question claims

---

## Audit Procedure

### Step 1: Identify All Claims

List all claims made during the period:

| Claim ID | Claim | Claim Type | Classification |
|----------|-------|------------|----------------|
| [Claim 1] | [description] | [Completion/Quality/Progress/etc] | [OBSERVED/INFERRED/ASSUMED/UNKNOWN] |
| [Claim 2] | [description] | [Completion/Quality/Progress/etc] | [OBSERVED/INFERRED/ASSUMED/UNKNOWN] |
| [Claim 3] | [description] | [Completion/Quality/Progress/etc] | [OBSERVED/INFERRED/ASSUMED/UNKNOWN] |

**Total Claims:** [count]

### Step 2: Verify Evidence Classification

For each claim, verify the classification is correct:

**Claim 1: [Claim Description]**
- **Current Classification:** [OBSERVED/INFERRED/ASSUMED/UNKNOWN]
- **Evidence Provided:** [description]
- **Verification:**
  - Is it directly witnessed/measured? [YES/NO]
  - Can it be independently verified? [YES/NO]
  - Is it logically derived? [YES/NO]
  - Is it assumed without evidence? [YES/NO]
  - Is it unknown? [YES/NO]
- **Correct Classification:** [OBSERVED/INFERRED/ASSUMED/UNKNOWN]
- **Classification Correct:** [YES/NO]
- **If Incorrect:** [what it should be]

**Claim 2: [Claim Description]**
- **Current Classification:** [OBSERVED/INFERRED/ASSUMED/UNKNOWN]
- **Evidence Provided:** [description]
- **Verification:**
  - Is it directly witnessed/measured? [YES/NO]
  - Can it be independently verified? [YES/NO]
  - Is it logically derived? [YES/NO]
  - Is it assumed without evidence? [YES/NO]
  - Is it unknown? [YES/NO]
- **Correct Classification:** [OBSERVED/INFERRED/ASSUMED/UNKNOWN]
- **Classification Correct:** [YES/NO]
- **If Incorrect:** [what it should be]

[Continue for all claims]

### Step 3: Assess Evidence Quality

For each claim, assess evidence quality:

**Claim 1: [Claim Description]**

**Relevance:**
- Does evidence directly support claim? [YES/NO]
- Assessment: [HIGH/MEDIUM/LOW]

**Reliability:**
- Is evidence source trustworthy? [YES/NO]
- Assessment: [HIGH/MEDIUM/LOW]

**Recency:**
- Is evidence current? [YES/NO]
- Assessment: [HIGH/MEDIUM/LOW]

**Completeness:**
- Is evidence sufficient? [YES/NO]
- Assessment: [HIGH/MEDIUM/LOW]

**Overall Quality:** [HIGH/MEDIUM/LOW]

**Claim 2: [Claim Description]**

**Relevance:**
- Does evidence directly support claim? [YES/NO]
- Assessment: [HIGH/MEDIUM/LOW]

**Reliability:**
- Is evidence source trustworthy? [YES/NO]
- Assessment: [HIGH/MEDIUM/LOW]

**Recency:**
- Is evidence current? [YES/NO]
- Assessment: [HIGH/MEDIUM/LOW]

**Completeness:**
- Is evidence sufficient? [YES/NO]
- Assessment: [HIGH/MEDIUM/LOW]

**Overall Quality:** [HIGH/MEDIUM/LOW]

[Continue for all claims]

### Step 4: Verify Evidence Requirements by Claim Type

Check if claims meet minimum evidence requirements:

**Completion Claims:**
- Required Level: OBSERVED
- Claims Audited: [count]
- Meeting Requirement: [count]
- Not Meeting Requirement: [count]
- **Violations:**
  - [Claim 1] - [current classification] - [should be OBSERVED]
  - [Claim 2] - [current classification] - [should be OBSERVED]

**Quality Claims:**
- Required Level: OBSERVED or INFERRED
- Claims Audited: [count]
- Meeting Requirement: [count]
- Not Meeting Requirement: [count]
- **Violations:**
  - [Claim 1] - [current classification] - [should be OBSERVED/INFERRED]
  - [Claim 2] - [current classification] - [should be OBSERVED/INFERRED]

**Progress Claims:**
- Required Level: OBSERVED or INFERRED
- Claims Audited: [count]
- Meeting Requirement: [count]
- Not Meeting Requirement: [count]
- **Violations:**
  - [Claim 1] - [current classification] - [should be OBSERVED/INFERRED]
  - [Claim 2] - [current classification] - [should be OBSERVED/INFERRED]

**Risk Claims:**
- Required Level: INFERRED or ASSUMED
- Claims Audited: [count]
- Meeting Requirement: [count]
- Not Meeting Requirement: [count]
- **Violations:**
  - [Claim 1] - [current classification] - [should be INFERRED/ASSUMED]
  - [Claim 2] - [current classification] - [should be INFERRED/ASSUMED]

**Prediction Claims:**
- Required Level: INFERRED or ASSUMED
- Claims Audited: [count]
- Meeting Requirement: [count]
- Not Meeting Requirement: [count]
- **Violations:**
  - [Claim 1] - [current classification] - [should be INFERRED/ASSUMED]
  - [Claim 2] - [current classification] - [should be INFERRED/ASSUMED]

### Step 5: Identify Evidence Gaps

Identify claims with insufficient evidence:

**Gap 1:**
- **Claim:** [description]
- **Missing Evidence:** [what is missing]
- **Impact:** [consequence]
- **Plan to Obtain:** [how to get it]
- **Timeline:** [when]

**Gap 2:**
- **Claim:** [description]
- **Missing Evidence:** [what is missing]
- **Impact:** [consequence]
- **Plan to Obtain:** [how to get it]
- **Timeline:** [when]

### Step 6: Check for Common Evidence Failures

Assess for common evidence failures:

**Failure 1: Confidence as Evidence**
- [ ] Claims presented as confident without evidence
- **Assessment:** [PRESENT/ABSENT]
- **If Present:** [details]

**Failure 2: Authority as Evidence**
- [ ] "Documentation says so" treated as sufficient
- **Assessment:** [PRESENT/ABSENT]
- **If Present:** [details]

**Failure 3: Recency Bias**
- [ ] Recent evidence weighted more heavily
- **Assessment:** [PRESENT/ABSENT]
- **If Present:** [details]

**Failure 4: Confirmation Bias**
- [ ] Only supporting evidence sought
- **Assessment:** [PRESENT/ABSENT]
- **If Present:** [details]

**Failure 5: Anecdotal Evidence**
- [ ] Single observations treated as general truths
- **Assessment:** [PRESENT/ABSENT]
- **If Present:** [details]

**Failure 6: Assumption Promotion**
- [ ] Assumptions presented as observations
- **Assessment:** [PRESENT/ABSENT]
- **If Present:** [details]

### Step 7: Calculate Evidence Quality Score

**Classification Summary:**
- OBSERVED: [count] - [quality score]
- INFERRED: [count] - [quality score]
- ASSUMED: [count] - [quality score]
- UNKNOWN: [count] - [N/A]

**Quality Weights:**
- OBSERVED: 1.0
- INFERRED: 0.75
- ASSUMED: 0.5
- UNKNOWN: 0.0

**Calculation:**
- OBSERVED contribution: [count × 1.0 × quality]
- INFERRED contribution: [count × 0.75 × quality]
- ASSUMED contribution: [count × 0.5 × quality]
- UNKNOWN contribution: [count × 0.0]

**Overall Evidence Quality Score:** [0-100%]

**Quality Status:**
- 90-100%: EXCELLENT
- 70-89%: GOOD
- 50-69%: FAIR
- 30-49%: POOR
- 0-29%: CRITICAL

---

## Output Format

### Evidence Audit Report

```
EVIDENCE AUDIT REPORT
Date: [date]
Auditor: [name]
Session: [session ID]
Trigger: [what triggered this audit]

CLAIMS AUDITED:
Total Claims: [count]
By Type:
  - Completion: [count]
  - Quality: [count]
  - Progress: [count]
  - Risk: [count]
  - Prediction: [count]

CLASSIFICATION SUMMARY:
OBSERVED: [count] - [%] - Quality: [HIGH/MEDIUM/LOW]
INFERRED: [count] - [%] - Quality: [HIGH/MEDIUM/LOW]
ASSUMED: [count] - [%] - Quality: [HIGH/MEDIUM/LOW]
UNKNOWN: [count] - [%] - Quality: [N/A]

CLASSIFICATION CORRECTNESS:
Correct Classifications: [count]
Incorrect Classifications: [count]
Violations:
  - [Claim 1] - [current] - [should be]
  - [Claim 2] - [current] - [should be]

REQUIREMENT VIOLATIONS:
Completion Claims Not Meeting Requirement: [count]
Quality Claims Not Meeting Requirement: [count]
Progress Claims Not Meeting Requirement: [count]
Risk Claims Not Meeting Requirement: [count]
Prediction Claims Not Meeting Requirement: [count]

EVIDENCE GAPS:
Gap 1: [description] - Impact: [assessment] - Plan: [how to resolve]
Gap 2: [description] - Impact: [assessment] - Plan: [how to resolve]

COMMON FAILURES:
- Confidence as Evidence: [PRESENT/ABSENT]
- Authority as Evidence: [PRESENT/ABSENT]
- Recency Bias: [PRESENT/ABSENT]
- Confirmation Bias: [PRESENT/ABSENT]
- Anecdotal Evidence: [PRESENT/ABSENT]
- Assumption Promotion: [PRESENT/ABSENT]

EVIDENCE QUALITY SCORE: [0-100%]
STATUS: [EXCELLENT/GOOD/FAIR/POOR/CRITICAL]

RECOMMENDED ACTIONS:
1. [Action 1] - [priority] - [timeline]
2. [Action 2] - [priority] - [timeline]

NEXT AUDIT: [when]
```

---

## Decision Framework

Based on evidence quality score:

### EXCELLENT (90-100%)
- Evidence is strong
- No action required
- Continue current work

### GOOD (70-89%)
- Evidence is adequate
- Minor improvements possible
- Continue with monitoring

### FAIR (50-69%)
- Evidence has gaps
- Address critical gaps
- Re-audit after corrections

### POOR (30-49%)
- Evidence is insufficient
- Halt claims requiring evidence
- Obtain missing evidence
- Re-audit before proceeding

### CRITICAL (0-29%)
- Evidence is critically insufficient
- Halt all work
- Obtain critical evidence
- Re-evaluate approach

---

## Evidence Collection Strategies

### For OBSERVED Evidence
- Define observation methods
- Use measurement tools
- Document observation process
- Ensure reproducibility

### For INFERRED Evidence
- Identify underlying evidence
- Verify logical chains
- Check for fallacies
- Consider alternatives

### For ASSUMED Evidence
- State assumptions explicitly
- Identify basis for assumptions
- Plan verification
- Monitor for validity

### For UNKNOWN
- Acknowledge unknowns
- Identify needed evidence
- Plan collection
- Assess impact of proceeding

---

## Follow-Up Actions

### If Evidence Quality is EXCELLENT or GOOD
- Document clean audit
- Continue current work
- Schedule next audit

### If Evidence Quality is FAIR
- Address identified gaps
- Correct classification errors
- Re-audit after corrections

### If Evidence Quality is POOR or CRITICAL
- Halt work requiring evidence
- Obtain missing evidence
- Correct classification errors
- Re-audit before proceeding

---

## Audit Checklist

Before completing audit, verify:
- [ ] All claims identified
- [ ] Classification verified
- [ ] Evidence quality assessed
- [ ] Requirements checked
- [ ] Evidence gaps identified
- [ ] Common failures assessed
- [ ] Quality score calculated
- [ ] Recommended actions determined
- [ ] Next audit scheduled
