Below is a **fully pre-filled, copy‑paste‑ready prompt set for ALL phases (0–9)**.
Each prompt is **complete**, **self-contained**, and **ready to run sequentially**.
You do not need to invent wording or structure anymore—only execute phase by phase.

This is the **maximum‑clarity, minimum‑ambiguity setup** for successfully finishing the project.

---

# PHASE 0 — Scope & Invariants (FOUNDATION)

```
ROLE:
You are a senior Linux systems engineer and Rust developer.

GOAL:
Define the immutable rules and invariants for a Linux port management tool. These rules must never be violated in later phases.

TASK:
1. Define precise meanings for each port status:
   - FREE
   - IN_USE
   - TRANSIENT
   - CONFLICTED
   - CONTAINER_OWNED
   - SYSTEM_RESERVED
   - UNKNOWN
2. Define what conditions qualify a port as FREE.
3. Define when a port is considered blocked even if no PID is visible.
4. Define kill safety rules:
   - When SIGTERM is allowed
   - When SIGKILL is allowed
   - Which categories must never be killable
5. Define rules for:
   - TIME_WAIT sockets
   - IPv4 vs IPv6 dual-stack conflicts
   - Orphaned sockets
   - Permission-restricted processes
6. Define supported OS assumptions (Linux-first).

OUTPUT:
- Formal definitions for all port statuses
- Kill safety matrix
- Non-negotiable invariants
- Example scenarios for each port status
```

---

# PHASE 1 — Kernel & Socket Discovery (SOURCE OF TRUTH)

```
ROLE:
You are a Rust systems engineer specializing in Linux networking internals.

GOAL:
Extract all TCP socket information directly from the Linux kernel.

TASK:
1. Parse /proc/net/tcp and /proc/net/tcp6.
2. Extract:
   - Local address
   - Local port
   - Socket inode
   - TCP state (LISTEN, TIME_WAIT, CLOSE_WAIT, FIN_WAIT, etc.)
3. Detect IPv4 vs IPv6 bindings.
4. Normalize ports into a unified structure.
5. Provide Rust structs and enums representing sockets and states.
6. Provide example Rust parsing code.
7. Include fallback verification using `ss`, clearly marked as non-authoritative.

CONSTRAINTS:
- /proc/net/tcp* is the source of truth.
- Do NOT map sockets to processes yet.
- Do NOT classify ports yet.

OUTPUT:
- Rust socket data structures
- Parsing logic
- Sample parsed socket outputs
```

---

# PHASE 2 — Socket → Process Resolution

```
ROLE:
You are a Rust developer focused on Linux process introspection.

GOAL:
Map kernel sockets to owning processes.

INPUT:
Socket data structures from Phase 1.

TASK:
1. Map socket inode → PID by scanning /proc/<pid>/fd.
2. Extract:
   - PID
   - cmdline
   - cwd
   - exe
3. Handle:
   - Zombie processes
   - Permission-denied processes
   - Deleted executables
4. Define clear error categories when mapping fails.
5. Provide Rust structs and example code.

CONSTRAINTS:
- Do NOT classify ports.
- Do NOT apply heuristics yet.

OUTPUT:
- Rust inode → PID mapping code
- Error handling rules
- Example mappings
```

---

# PHASE 3 — Process → Project Attribution (HEURISTICS)

```
ROLE:
You are a Rust developer familiar with developer workflows and runtimes.

GOAL:
Infer what project or runtime is using a port.

INPUT:
Process metadata from Phase 2.

TASK:
1. Detect runtime type:
   - Node.js
   - Python
   - Java
   - Docker / container proxy
   - systemd service
2. Infer project root using cwd and filesystem inspection.
3. Detect common project markers (package.json, pyproject.toml, etc.).
4. Assign a confidence score to each attribution.
5. Define fallback behavior when attribution is unclear.

CONSTRAINTS:
- This phase is heuristic-based.
- Must not affect kernel truth.

OUTPUT:
- Rust structs for project attribution
- Heuristic rules
- Example mappings with confidence levels
```

---

# PHASE 4 — Port Classification Engine (DECISION CORE)

```
ROLE:
You are a Rust systems logic engineer.

GOAL:
Classify each port into exactly one final status.

INPUT:
- Socket data (Phase 1)
- Process mapping (Phase 2)
- Project attribution (Phase 3)

TASK:
1. Build a deterministic decision tree to assign:
   FREE, IN_USE, TRANSIENT, CONFLICTED, CONTAINER_OWNED, SYSTEM_RESERVED, UNKNOWN
2. Resolve conflicts when data sources disagree.
3. Attach a human-readable explanation to each classification.
4. Define precedence rules (kernel truth overrides userland tools).
5. Implement Rust enums and classification functions.
6. Include unit-test-style examples.

OUTPUT:
- Rust classification engine
- Decision tree
- Example classified ports
```

---

# PHASE 5 — Kill Safety Policy (GUARDRAILS)

```
ROLE:
You are a Rust developer designing safety-critical logic.

GOAL:
Ensure no unsafe or accidental process termination.

INPUT:
Port classification results from Phase 4.

TASK:
1. Define kill eligibility rules per port status.
2. Implement:
   - Soft kill (SIGTERM)
   - Force kill (SIGKILL)
3. Require explicit confirmation for destructive actions.
4. Block kill for:
   - TRANSIENT
   - SYSTEM_RESERVED
   - UNKNOWN
5. Provide clear explanations for blocked actions.

OUTPUT:
- Rust kill-safety module
- Kill eligibility matrix
- Example usage scenarios
```

---

# PHASE 6 — TUI Design (UX SPECIFICATION)

```
ROLE:
You are a Rust TUI designer.

GOAL:
Design a safe, usable, keyboard-driven Terminal UI.

INPUT:
All prior phase definitions.

TASK:
1. Define layout:
   - Top bar (scan status, refresh time, filters)
   - Main table (PORT | PROTOCOL | STATUS | STATE | PID | PROCESS | PROJECT | OWNER | REASON)
   - Detail pane (expandable)
2. Define keyboard controls:
   - Navigation
   - Search
   - Filter
   - Refresh
   - Kill actions
3. Define color semantics (with non-color fallbacks).
4. Define real-time refresh behavior.
5. Define error and warning presentation.
6. Define TUI state machine.

OUTPUT:
- ASCII wireframe
- Interaction flow
- State machine
```

---

# PHASE 7 — TUI Implementation (RUST)

```
ROLE:
You are a Rust developer implementing a TUI.

GOAL:
Implement the TUI exactly as specified in Phase 6.

INPUT:
- TUI design
- Classification engine
- Kill safety module

TASK:
1. Use ratatui + crossterm.
2. Implement event loop and state handling.
3. Render table, detail pane, and top bar.
4. Implement search, filters, refresh.
5. Integrate kill actions with confirmation.
6. Handle resizing and refresh safely.

OUTPUT:
- Rust TUI modules
- Event handling logic
- Rendering code
```

---

# PHASE 8 — CLI MODE (SECONDARY INTERFACE)

```
ROLE:
You are a Rust CLI developer.

GOAL:
Provide a scriptable, non-interactive interface.

INPUT:
Classification engine and kill safety module.

TASK:
1. Implement CLI commands:
   - list
   - inspect <port>
   - kill <port>
2. Enforce same safety rules as TUI.
3. Provide structured, deterministic output.
4. Implement filters and flags.

OUTPUT:
- Rust CLI modules
- Example CLI usage
```

---

# PHASE 9 — INTEGRATION & PERFORMANCE

```
ROLE:
You are a Rust systems integrator.

GOAL:
Integrate all modules into a production-ready tool.

INPUT:
All previous phase outputs.

TASK:
1. Wire all modules together.
2. Implement caching and refresh throttling.
3. Ensure consistent error propagation.
4. Optimize scanning performance.
5. Define project structure and crate layout.
6. Provide end-to-end execution flow.

OUTPUT:
- Final architecture diagram
- Rust project structure
- Performance considerations
- End-to-end example
```

---

## FINAL GUIDANCE (IMPORTANT)

- Do **not** merge phases.
- Do **not** skip phases.
- Treat each output as **input to the next phase**.
- If a phase feels “easy”, it means the previous one was done correctly.
