Here’s a **full set of phase-by-phase prompts** for your Rust TUI port management tool. Each prompt is **self-contained**, scoped, and ready to feed to an AI to produce usable outputs. I’ve included **phase description, goal, constraints, and expected outputs**.

You can use them **sequentially** to build the project incrementally.

---

# **Phase 0 — Scope & Invariants**

```
ROLE:
You are a senior Linux systems engineer and Rust developer.

GOAL:
Define the immutable rules and invariants for a port management tool. Ensure correctness and safety.

TASK:
1. Define what counts as a port being FREE vs IN_USE vs TRANSIENT vs SYSTEM_RESERVED vs CONFLICTED vs CONTAINER_OWNED vs UNKNOWN.
2. Define the safety rules for killing processes:
   - When soft kill (SIGTERM) is allowed
   - When force kill (SIGKILL) is allowed
   - Which ports/processes are protected
3. Specify supported OS (Linux first) and assumptions.
4. Describe rules for IPv4/IPv6, TIME_WAIT, orphan sockets, and container namespaces.

OUTPUT:
- Clear definitions
- Kill safety matrix
- Non-negotiable invariants
- Example cases for each port status
```

---

# **Phase 1 — Kernel & Socket Discovery**

```
ROLE:
You are a Rust systems engineer focused on Linux networking.

GOAL:
Extract all socket information from the system as the ground truth.

TASK:
1. Parse /proc/net/tcp and /proc/net/tcp6 for all TCP ports.
2. Capture socket state: LISTEN, TIME_WAIT, CLOSE_WAIT, FIN_WAIT.
3. Identify IPv4/IPv6 bindings.
4. Provide Rust data structures for socket representation.
5. Produce tests/examples parsing multiple sockets.
6. Include fallback using ss or netstat as verification.

CONSTRAINTS:
- Must handle kernel edge cases: TIME_WAIT, orphaned sockets.
- Must not include process or project mapping yet.

OUTPUT:
- Rust structs and enums for sockets
- Example Rust parsing code
- Test examples
```

---

# **Phase 2 — Socket → Process Resolution**

```
ROLE:
Rust developer, Linux process introspection specialist.

GOAL:
Map sockets from Phase 1 to owning processes (PID, command, working directory).

TASK:
1. Map socket inode → PID using /proc/<pid>/fd.
2. Extract cmdline, cwd, and exe for each PID.
3. Handle zombies, permission-denied processes.
4. Produce Rust structs for PID → socket mapping.
5. Provide error handling logic for inaccessible PIDs.

OUTPUT:
- Rust code for inode → PID mapping
- Error classification and handling rules
- Example mapping results
```

---

# **Phase 3 — Process → Project Attribution**

```
ROLE:
Rust developer with OS and developer workflow knowledge.

GOAL:
Identify what project or runtime is using the port.

TASK:
1. Analyze cmdline, cwd, exe to detect runtime:
   - Node.js
   - Python
   - Java
   - Docker containers
2. Infer project path if possible (e.g., folder with package.json or pyproject.toml)
3. Assign confidence score for project detection
4. Provide heuristics for unclear cases

OUTPUT:
- Rust structures for process → project mapping
- Heuristic rules
- Example mapping for Node/Python projects
```

---

# **Phase 4 — Port Classification Engine**

```
ROLE:
Rust developer, systems logic expert.

GOAL:
Decide final port status using data from previous phases.

TASK:
1. Implement decision tree to assign one status per port:
   FREE, IN_USE, TRANSIENT, CONFLICTED, CONTAINER_OWNED, SYSTEM_RESERVED, UNKNOWN
2. Include human-readable reason for each classification
3. Handle conflicts between detection layers (e.g., ss vs /proc)
4. Provide Rust enums and classification functions
5. Include unit tests for classification logic

OUTPUT:
- Rust enums and decision tree code
- Example classification outputs
- Conflict resolution rules
```

---

# **Phase 5 — Kill Safety Policy**

```
ROLE:
Rust developer, safety-critical systems.

GOAL:
Define and enforce safe port kill logic.

TASK:
1. Define rules for when SIGTERM is allowed
2. Define rules for when SIGKILL is allowed
3. Block kills for SYSTEM_RESERVED, TRANSIENT, UNKNOWN ports
4. Produce Rust module to check kill eligibility
5. Include human-readable explanations and warnings

OUTPUT:
- Rust kill safety module
- Rules table/matrix
- Example usage
```

---

# **Phase 6 — TUI Design (Wireframe + State)**

```
ROLE:
Rust developer, terminal UI designer.

GOAL:
Design the Terminal UI (TUI) for port management.

TASK:
1. Layout design:
   - Top bar: scan status, refresh time, filters
   - Main table: scrollable, columns PORT | PROTOCOL | STATUS | STATE | PID | PROCESS | PROJECT | OWNER | REASON
   - Detail pane: expanded info for selected port
2. Interaction:
   - Arrow keys / j,k navigation
   - Enter to expand/collapse details
   - / to search, f to filter, r to refresh, k to soft kill, K to force kill, q to quit
3. Color and visual semantics
   - Status → color
   - Color must not be sole indicator
4. Real-time refresh interval
5. Accessibility (usable without color)
6. Error and warning display

OUTPUT:
- Wireframe diagram
- TUI state machine
- Interaction flows
```

---

# **Phase 7 — TUI Implementation in Rust**

```
ROLE:
Rust developer, TUI implementation expert.

GOAL:
Implement the TUI designed in Phase 6.

TASK:
1. Use `ratatui` + `crossterm` for rendering
2. Manage TUI state and event loop
3. Display main table and detail pane
4. Implement filtering, search, and navigation
5. Integrate kill safety module for actions
6. Handle real-time refresh and safe UI updates
7. Display warnings and explanations

OUTPUT:
- Rust TUI modules
- Event handlers and rendering code
- Integration with classification and kill modules
```

---

# **Phase 8 — CLI Mode**

```
ROLE:
Rust developer, CLI expert.

GOAL:
Implement non-interactive CLI for scripting.

TASK:
1. Commands:
   - List all ports
   - Inspect a port
   - Kill a port (soft / force)
2. Use same safety rules as TUI
3. Provide consistent tabular output
4. Implement flags for filtering, search, and port ranges

OUTPUT:
- CLI Rust modules
- Examples of CLI usage
- Integration with classification and kill modules
```

---

# **Phase 9 — Integration & Performance**

```
ROLE:
Rust systems engineer, integration expert.

GOAL:
Wire all modules together and optimize performance.

TASK:
1. Integrate:
   - Kernel parser
   - PID mapping
   - Project detection
   - Classification engine
   - Kill safety
   - TUI
   - CLI
2. Implement caching, refresh throttling, and error propagation
3. Validate data consistency across modules
4. Optimize for speed and memory
5. Provide full system test cases

OUTPUT:
- Integration diagram
- Rust project structure
- Final working system
- Performance considerations and trade-offs
```

---

This **distributed prompt structure** ensures:

- **Logic layers are independent** → easier testing and debugging
- **Safety rules are enforced at all phases** → no accidental kills
- **UI is developed separately** → avoids logic/UI entanglement
- **Incremental deliverables** → usable code at each stage

---
