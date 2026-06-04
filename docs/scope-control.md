# Scope Control Model

## The Four-Layer Scope Model

MIF implements a four-layer scope hierarchy. Every task must trace upward through all four layers.

```
┌─────────────────────────────────────────────┐
│ STRATEGIC LAYER                              │
│ Mission, Vision, Values, Success Criteria    │
│ "Why are we doing this?"                     │
└─────────────────────┬───────────────────────┘
                      │
┌─────────────────────▼───────────────────────┐
│ OPERATIONAL LAYER                            │
│ Objectives, Milestones, Deliverables         │
│ "What are we trying to achieve?"             │
└─────────────────────┬───────────────────────┘
                      │
┌─────────────────────▼───────────────────────┐
│ TACTICAL LAYER                               │
│ Tasks, Sub-goals, Work Streams               │
│ "How will we achieve it?"                    │
└─────────────────────┬───────────────────────┘
                      │
┌─────────────────────▼───────────────────────┐
│ EXECUTION LAYER                              │
│ Actions, Steps, Individual Operations        │
│ "What are we doing right now?"               │
└─────────────────────────────────────────────┘
```

---

## Layer Definitions

### Strategic Layer
**Purpose:** Define the fundamental purpose and boundaries of the mission.
**Contents:**
- Mission statement
- Vision statement
- Core values
- Success criteria (measurable)
- Failure conditions
- Stakeholder definition
- Constraint boundaries

**Stability:** Changes rarely. Requires explicit mission change protocol.

### Operational Layer
**Purpose:** Translate strategy into concrete objectives and deliverables.
**Contents:**
- Primary objectives (3-5)
- Secondary objectives (optional)
- Milestones with dates
- Deliverable definitions
- Resource constraints
- Dependency map

**Stability:** Changes occasionally. Requires operational review.

### Tactical Layer
**Purpose:** Break objectives into manageable work streams.
**Contents:**
- Task groups
- Sub-goals
- Work stream definitions
- Task dependencies
- Priority assignments
- Owner assignments

**Stability:** Changes frequently. Managed through sprint/task management.

### Execution Layer
**Purpose:** Define individual actions and operations.
**Contents:**
- Individual steps
- Tool selections
- Input/output specifications
- Time estimates
- Verification criteria

**Stability:** Changes constantly. Managed in real-time.

---

## Traceability Requirements

### The Traceability Chain

Every task at the Execution Layer must be traceable upward:
```
Execution Task → Tactical Work Stream → Operational Objective → Strategic Mission
```

### Traceability Verification

For each execution task, answer:

1. **Which tactical work stream does this task belong to?**
2. **Which operational objective does this work stream serve?**
3. **Which strategic mission does this objective support?**
4. **Does this task directly contribute to the objective?**

### Traceability Failure

If any link in the chain cannot be established:

```
╔══════════════════════════════════════════════════════════╗
║                   SCOPE VIOLATION                        ║
╠══════════════════════════════════════════════════════════╣
║ Task: [task description]                                  ║
║ Failure Point: [which link is broken]                     ║
║                                                           ║
║ Required Action:                                          ║
║ 1. Halt task execution                                   ║
║ 2. Document the violation                                ║
║ 3. Escalate to mission owner                             ║
║ 4. Await scope clarification or task termination         ║
╚══════════════════════════════════════════════════════════╝
```

---

## Scope Boundary Definitions

### In-Scope Definition
Work that directly contributes to a defined objective through an unbroken traceability chain.

### Out-of-Scope Definition
Work that cannot be traced to a defined objective, or that violates explicit constraints.

### Boundary Zone Definition
Work that is adjacent to defined objectives and may or may not contribute. Requires explicit evaluation.

---

## Scope Creep Patterns

### Pattern 1: Mission Expansion
**Symptom:** The mission statement grows to include new objectives.
**Example:** "Build a login page" becomes "Build a complete authentication system with SSO, MFA, and password recovery."
**Prevention:** Require explicit mission change protocol for any addition to strategic layer.

### Pattern 2: Objective Inflation
**Symptom:** Objectives accumulate beyond original scope.
**Example:** A research task adds "and write a literature review" and "and create a presentation."
**Prevention:** Cap the number of operational objectives. Require removal before addition.

### Pattern 3: Task Proliferation
**Symptom:** Tasks multiply within a work stream.
**Example:** "Fix the login bug" spawns "refactor the auth module" and "update the test suite."
**Prevention:** Require new tasks to be explicitly linked to existing objectives.

### Pattern 4: Tool Expansion
**Symptom:** New tools, libraries, or services are introduced without justification.
**Example:** A simple script requires a database, a message queue, and a caching layer.
**Prevention:** Require tool justification through traceability chain.

### Pattern 5: Perfectionism Creep
**Symptom:** Quality standards exceed mission requirements.
**Example:** A prototype is productionized beyond what the mission requires.
**Prevention:** Define "good enough" criteria explicitly.

---

## Scope Audit Procedure

### Frequency
- At every task boundary
- At every session start
- When new tasks are proposed
- When tools or approaches change

### Procedure

1. **List all active tasks**
2. **For each task, identify the tactical work stream**
3. **For each work stream, identify the operational objective**
4. **For each objective, identify the strategic mission**
5. **Verify direct contribution at each level**
6. **Flag any broken chains as SCOPE VIOLATION**
7. **Document all violations**
8. **Escalate violations to mission owner**

### Output Format

```
SCOPE AUDIT REPORT
Date: [date]
Auditor: [agent/human]
Session: [session ID]

ACTIVE TASKS: [count]
TRACEABLE: [count]
VIOLATIONS: [count]

VIOLATIONS:
1. Task: [description]
   Broken Link: [which layer transition fails]
   Recommendation: [halt/escalate/continue with caution]

OVERALL SCOPE INTEGRITY: [percentage]
STATUS: [PASS / FAIL / WARNING]
```

---

## Scope Management Rules

### Rule 1: No Orphan Tasks
Every task must belong to a work stream. Tasks without a home are scope violations.

### Rule 2: No Orphan Work Streams
Every work stream must serve an objective. Work streams without a purpose are scope violations.

### Rule 3: No Orphan Objectives
Every objective must support the mission. Objectives without strategic connection are scope violations.

### Rule 4: Explicit Boundaries
Scope boundaries must be explicitly defined. Ambiguity is not flexibility—it is risk.

### Rule 5: Change Protocol
Any change to scope must follow the change protocol. Ad-hoc changes are prohibited.

### Rule 6: Documentation
All scope decisions must be documented. Undocumented scope changes are violations.

---

## Scope Change Protocol

### Step 1: Proposal
Document the proposed change, including:
- What is changing
- Why it's needed
- What it affects
- What it costs

### Step 2: Impact Analysis
Evaluate the change against:
- Current objectives
- Resource constraints
- Timeline implications
- Risk implications

### Step 3: Approval
Obtain explicit approval from:
- Mission owner (for strategic changes)
- Objective owner (for operational changes)
- Work stream owner (for tactical changes)

### Step 4: Implementation
Execute the change with:
- Updated documentation
- Communicated changes
- Adjusted traceability chains

### Step 5: Verification
Confirm that:
- All traceability chains are intact
- No new violations were introduced
- The change achieved its purpose
