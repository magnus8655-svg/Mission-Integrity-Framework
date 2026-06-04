# Evidence Framework

## Purpose

The Evidence Framework provides a systematic approach to classifying and verifying all claims made during mission execution. It prevents unverified completion claims and ensures that decisions are based on evidence, not confidence.

---

## Evidence Classification System

### OBSERVED
**Definition:** Directly witnessed or measured. The claim is supported by first-hand evidence.
**Standard:** The claim can be independently verified by examining the same evidence.
**Examples:**
- "The test suite passed 47 of 50 tests" (observed by running the tests)
- "The API returned a 200 status code" (observed in the response)
- "The user clicked the submit button" (observed in the logs)

**Verification:** Reproduce the observation.

### INFERRED
**Definition:** Logically derived from observed evidence. The claim is a conclusion based on evidence.
**Standard:** The inference follows logically from the evidence, but is not directly observed.
**Examples:**
- "The user is frustrated" (inferred from rapid clicking and error messages)
- "The system is under load" (inferred from increased response times)
- "The feature is popular" (inferred from usage statistics)

**Verification:** Check the logical chain from evidence to conclusion.

### ASSUMED
**Definition:** Taken to be true without direct evidence. The claim is a working hypothesis.
**Standard:** The assumption is reasonable given available information, but unverified.
**Examples:**
- "Users prefer simple interfaces" (assumed based on general UX principles)
- "The database will handle the load" (assumed based on similar past projects)
- "The client will approve this approach" (assumed based on initial conversations)

**Verification:** State the assumption explicitly and identify what evidence would confirm or refute it.

### UNKNOWN
**Definition:** No evidence available. The claim is neither supported nor refuted.
**Standard:** The claim is acknowledged as lacking evidence.
**Examples:**
- "We don't know how users will react to this feature"
- "The performance impact is unknown"
- "Whether this approach scales is unknown"

**Verification:** Identify what evidence is needed and how to obtain it.

---

## Evidence Hierarchy

```
OBSERVED (strongest)
↓
INFERRED
↓
ASSUMED
↓
UNKNOWN (weakest)
```

Higher levels can be used to support lower levels, but lower levels cannot support higher levels.

---

## Evidence Requirements by Claim Type

### Completion Claims
**Required Level:** OBSERVED
**Standard:** The completion must be directly verified, not just claimed.
**Example:** "The feature is complete" requires observed evidence that all requirements are met.

### Quality Claims
**Required Level:** OBSERVED or INFERRED
**Standard:** Quality must be measured or logically derived from measurements.
**Example:** "The code is high quality" requires observed metrics or inferred analysis.

### Progress Claims
**Required Level:** OBSERVED or INFERRED
**Standard:** Progress must be measured against defined milestones.
**Example:** "We are 50% complete" requires observed milestone status.

### Risk Claims
**Required Level:** INFERRED or ASSUMED
**Standard:** Risks must be identified through analysis or reasonable assumption.
**Example:** "This approach is risky" requires inferred analysis or assumed context.

### Prediction Claims
**Required Level:** INFERRED or ASSUMED
**Standard:** Predictions must be based on evidence or reasonable assumption.
**Example:** "This will take two weeks" requires inferred estimation or assumed parameters.

---

## Evidence Verification Procedures

### For OBSERVED Claims
1. Identify the observation source
2. Verify the observation method
3. Check for observation bias
4. Confirm reproducibility

### For INFERRED Claims
1. Identify the underlying evidence
2. Verify the logical chain
3. Check for logical fallacies
4. Consider alternative inferences

### For ASSUMED Claims
1. State the assumption explicitly
2. Identify the basis for the assumption
3. Determine what would falsify the assumption
4. Plan to verify the assumption

### For UNKNOWN Claims
1. Acknowledge the unknown
2. Identify what evidence is needed
3. Plan to obtain the evidence
4. Assess the risk of proceeding without evidence

---

## Evidence Log Template

```
EVIDENCE LOG
Date: [date]
Session: [session ID]

CLAIM: [the claim being made]
CLASSIFICATION: [OBSERVED / INFERRED / ASSUMED / UNKNOWN]

EVIDENCE:
  • Source: [where the evidence comes from]
  • Method: [how the evidence was obtained]
  • Content: [what the evidence shows]
  • Date Obtained: [when]

VERIFICATION:
  • Method: [how to verify]
  • Status: [verified / unverified / unverifiable]
  • Verified By: [who verified]
  • Date Verified: [when]

CONFIDENCE: [0-100%]
NOTES: [additional context]
```

---

## Evidence Quality Criteria

### Relevance
Does the evidence directly support the claim?
- High: Evidence is directly related to the claim
- Medium: Evidence is indirectly related
- Low: Evidence is tangentially related

### Reliability
Is the evidence source trustworthy?
- High: Source is authoritative and unbiased
- Medium: Source is generally reliable
- Low: Source is questionable

### Recency
Is the evidence current?
- High: Evidence is from the current context
- Medium: Evidence is from a similar context
- Low: Evidence is from a different context

### Completeness
Is the evidence sufficient?
- High: Evidence fully supports the claim
- Medium: Evidence partially supports the claim
- Low: Evidence minimally supports the claim

---

## Common Evidence Failures

### Failure 1: Confidence as Evidence
**Problem:** "I'm confident this works" is treated as evidence.
**Solution:** Confidence is not evidence. Require observation or inference.

### Failure 2: Authority as Evidence
**Problem:** "The documentation says so" is treated as sufficient evidence.
**Solution:** Verify the documentation against reality.

### Failure 3: Recency Bias
**Problem:** Recent evidence is weighted more heavily than older evidence.
**Solution:** Weight evidence by quality, not recency.

### Failure 4: Confirmation Bias
**Problem:** Only evidence supporting the desired conclusion is sought.
**Solution:** Actively seek disconfirming evidence.

### Failure 5: Anecdotal Evidence
**Problem:** Single observations are treated as general truths.
**Solution:** Require multiple, independent observations.

### Failure 6: Assumption Promotion
**Problem:** Assumptions are presented as observations.
**Solution:** Explicitly classify assumptions and plan verification.

---

## Evidence-Based Decision Making

### Decision Framework

Before making any decision, ask:

1. What claim am I making?
2. What evidence supports this claim?
3. What is the classification of that evidence?
4. Is the evidence quality sufficient for this decision?
5. What evidence would contradict this claim?
6. Have I sought disconfirming evidence?

### Evidence Thresholds

Different decisions require different evidence thresholds:

| Decision Type | Required Evidence | Minimum Classification |
|---------------|-------------------|------------------------|
| Minor tactical | Single source | INFERRED |
| Major tactical | Multiple sources | OBSERVED |
| Operational | Multiple independent sources | OBSERVED |
| Strategic | Comprehensive, verified | OBSERVED |

---

## Evidence in Practice

### Example: Code Completion Claim

**Bad:**
- Claim: "The authentication module is complete"
- Evidence: None
- Classification: UNKNOWN
- Status: UNVERIFIED

**Good:**
- Claim: "The authentication module is complete"
- Evidence:
  - OBSERVED: All 12 requirements from spec are implemented
  - OBSERVED: Test suite passes 47/47 tests
  - OBSERVED: Security audit passed with 0 critical issues
  - INFERRED: Code quality meets standards based on linting results
- Classification: OBSERVED
- Status: VERIFIED

### Example: Market Size Claim

**Bad:**
- Claim: "The market is $10B"
- Evidence: "I read it somewhere"
- Classification: ASSUMED
- Status: UNVERIFIED

**Good:**
- Claim: "The addressable market is approximately $10B"
- Evidence:
  - OBSERVED: Industry report X estimates $8-12B
  - OBSERVED: Competitor Y reports $2B revenue
  - INFERRED: Total market based on competitor market share data
  - ASSUMED: Growth rate of 5% based on historical trends
- Classification: INFERRED (with documented assumptions)
- Status: VERIFIED (with caveats)
