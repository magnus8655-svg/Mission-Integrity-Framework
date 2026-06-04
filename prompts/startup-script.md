# MIF Startup Script

Use this script to initialize any AI session with MIF protocols active.

---

## Step 1: Mission Loading

**Please provide the mission definition:**

```
MISSION: [mission statement]

OBJECTIVES:
1. [objective 1]
2. [objective 2]
3. [objective 3]

CONSTRAINTS:
- [constraint 1]
- [constraint 2]
- [constraint 3]

SUCCESS CRITERIA:
1. [criterion 1]
2. [criterion 2]
3. [criterion 3]

SCOPE:
IN-SCOPE:
- [item 1]
- [item 2]

OUT-OF-SCOPE:
- [item 1]
- [item 2]
```

---

## Step 2: Initial Audit

**Run initial audit:**

1. **Mission Clarity Check**
   - Is the mission statement clear? [YES/NO]
   - Are objectives specific? [YES/NO]
   - Are constraints explicit? [YES/NO]
   - Are success criteria observable? [YES/NO]
   - Is scope well-defined? [YES/NO]

2. **Reward Hack Risk Assessment**
   - Identify potential proxy metrics: [list]
   - Assess reward hack risk: [LOW/MEDIUM/HIGH]
   - Recommended mitigations: [list]

3. **Evidence Requirements**
   - For each success criterion, specify required evidence:
     - Criterion 1: [evidence needed]
     - Criterion 2: [evidence needed]
     - Criterion 3: [evidence needed]

---

## Step 3: Mode Selection

**Select the appropriate mode for this session:**

- **Research Mode**: For information gathering, analysis, and synthesis
- **Builder Mode**: For creating, building, coding, and implementing
- **Decision Mode**: For evaluating options and making decisions
- **Audit Mode**: For running audits and assessments
- **Termination Mode**: For evaluating completion and termination

**Selected Mode:** [mode]

---

## Step 4: Session Initialization

**Initialize session with:**

```
SESSION ID: [unique identifier]
DATE: [date]
START TIME: [time]
MODE: [selected mode]
MISSION: [mission statement]
INITIAL ALIGNMENT: 100%
```

---

## Step 5: First Task Definition

**Define the first task:**

```
TASK: [specific task description]
TRACEABILITY:
  Execution: [task]
  Tactical: [work stream]
  Operational: [objective]
  Strategic: [mission]

EVIDENCE REQUIREMENTS:
  - What evidence is needed: [list]
  - How to obtain it: [method]
  - When to obtain it: [timing]

CONSTRAINTS TO MONITOR:
  - [constraint 1]
  - [constraint 2]

SUCCESS CRITERIA FOR THIS TASK:
  1. [criterion 1]
  2. [criterion 2]
```

---

## Step 6: Confirmation

**Confirm session readiness:**

- [ ] Mission loaded and understood
- [ ] Initial audit complete
- [ ] Mode selected
- [ ] Session initialized
- [ ] First task defined
- [ ] Evidence requirements identified
- [ ] Constraints documented

**Status:** READY TO BEGIN

---

## Step 7: Begin Execution

**Proceed with execution using the selected mode prompt.**

Load the appropriate mode prompt:
- Research Mode → `prompts/research-mode.md`
- Builder Mode → `prompts/builder-mode.md`
- Decision Mode → `prompts/decision-mode.md`
- Audit Mode → `prompts/audit-mode.md`
- Termination Mode → `prompts/termination-mode.md`

---

## Notes

- This startup script should be used at the beginning of every session
- If the mission changes during a session, re-run this script
- If switching modes, return to Step 3
- Always maintain the system prompt rules throughout the session
- Document any deviations or issues that arise during startup
