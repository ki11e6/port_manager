To **successfully complete this project**, the prompt must **not** be a single monolith used once.
It should be **distributed across phases**, with each prompt having a **narrow responsibility**, **clear acceptance criteria**, and **non-overlapping scope**.

Below is the **correct prompt distribution strategy** for this project, followed by **why this works**, **what problem it solves**, and **pros / cons**.

---

## 1. Core principle (do not skip)

> **One prompt = one layer of the system**

If you ask an AI to design:

- kernel parsing
- process mapping
- classification
- TUI
- safety logic

…in one go, you will get:

- shallow implementations
- leaky abstractions
- missing edge cases
- inconsistent data models

---

## 2. Recommended prompt distribution (PHASED)

### PHASE 0 — Scope & invariants (foundation)

**Prompt goal:** Lock correctness rules that never change.

**Prompt responsibility**

- Non-negotiable invariants
- Definitions of “free” vs “blocked”
- Safety rules
- Supported OS

**Output expected**

- Written invariants
- Definitions
- Kill rules

**Why**
Prevents later contradictions.

---

### PHASE 1 — Kernel & socket discovery (ground truth)

**Prompt goal:** Extract raw socket data correctly.

**Prompt responsibility**

- `/proc/net/tcp`
- `/proc/net/tcp6`
- TCP states
- IPv4 vs IPv6

**Must NOT include**

- UI
- Kill logic
- Project heuristics

**Output expected**

- Rust structs
- Parsing logic
- Test cases

**Why**
This is your source of truth. If this is wrong, everything else is wrong.

---

### PHASE 2 — Socket → process resolution

**Prompt goal:** Map sockets to owning processes.

**Prompt responsibility**

- Inode → PID mapping
- `/proc/<pid>/fd`
- Permission failures
- Zombie processes

**Must NOT include**

- UI
- Kill logic

**Output expected**

- Deterministic mapping rules
- Error classification

**Why**
Most tools fail here.

---

### PHASE 3 — Process → project attribution

**Prompt goal:** Identify _what_ is using the port.

**Prompt responsibility**

- `cmdline`
- `cwd`
- Runtime heuristics (Node, Python, Docker)
- Project detection

**Must NOT include**

- UI
- Kill logic

**Output expected**

- Heuristic rules
- Confidence levels

**Why**
This is heuristic-heavy and must be isolated.

---

### PHASE 4 — Port classification engine

**Prompt goal:** Decide final port status.

**Prompt responsibility**

- Conflict resolution
- Status enum assignment
- Human-readable reasons

**Must NOT include**

- UI
- Kernel parsing

**Output expected**

- Decision tree
- Enum mapping

**Why**
Central correctness logic lives here.

---

### PHASE 5 — Kill safety policy

**Prompt goal:** Prevent destructive mistakes.

**Prompt responsibility**

- Kill eligibility
- Confirmation logic
- Signal selection

**Must NOT include**

- UI rendering
- Detection logic

**Output expected**

- Kill matrix
- Guard conditions

**Why**
Safety logic must be auditable and independent.

---

### PHASE 6 — TUI design (visual + interaction)

**Prompt goal:** Make the system usable.

**Prompt responsibility**

- Layout
- Key bindings
- Color semantics
- Refresh behavior
- Error display

**Must NOT include**

- Kernel parsing
- Process mapping

**Output expected**

- Wireframe
- State machine
- Interaction flows

**Why**
UI correctness ≠ logic correctness.

---

### PHASE 7 — TUI implementation in Rust

**Prompt goal:** Turn UI design into code.

**Prompt responsibility**

- `ratatui`
- State management
- Event loop
- Rendering

**Must NOT include**

- Detection logic

**Output expected**

- Rust modules
- Event handlers

---

### PHASE 8 — CLI (secondary interface)

**Prompt goal:** Enable scripting.

**Prompt responsibility**

- Command structure
- Flags
- Output format

**Why**
Keeps CLI from polluting TUI design.

---

### PHASE 9 — Integration & performance

**Prompt goal:** Make everything work together.

**Prompt responsibility**

- Module wiring
- Caching
- Refresh throttling
- Error propagation

**Output expected**

- Integration diagram
- Performance tradeoffs

---

## 3. Prompt distribution table (summary)

| Phase | Focus             | Output        |
| ----- | ----------------- | ------------- |
| 0     | Invariants        | Rules         |
| 1     | Kernel sockets    | Parser        |
| 2     | PID mapping       | Resolver      |
| 3     | Project detection | Heuristics    |
| 4     | Classification    | Decision tree |
| 5     | Kill safety       | Policy        |
| 6     | TUI design        | UX spec       |
| 7     | TUI code          | UI modules    |
| 8     | CLI               | Commands      |
| 9     | Integration       | Final system  |

---

## 4. Problems this distribution solves

### Solves

- Overloaded prompts
- Logic/UI entanglement
- Inconsistent data models
- Safety regressions
- Refactoring churn

### Does NOT solve

- Kernel limitations
- Permission boundaries
- Heuristic uncertainty

Those are inherent.

---

## 5. Pros and cons of distributed prompting

### Pros

- Higher correctness
- Easier debugging
- Replaceable modules
- Incremental progress
- Testability

### Cons

- More prompts to manage
- Requires discipline
- Slower initial velocity

For this project, **correctness > speed**.

---

## 6. Final recommendation (important)

Treat prompts like **design documents**, not questions.

If a prompt:

- touches more than one phase
- mixes UI and logic
- lacks acceptance criteria

…it should be split.

---
