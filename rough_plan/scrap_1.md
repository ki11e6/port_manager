Below is a **single, complete, production-grade prompt** that fully incorporates **Rust**, **deep port scanning**, **false-negative prevention**, and a **mandatory TUI (Terminal UI)** with explicit interaction, safety, and display rules.

No sections are optional. This prompt is intentionally strict to avoid weak or partial implementations.

---

## ✅ COMPLETE PROMPT — RUST + DEEP PORT SCAN + TUI

```
ROLE:
You are a senior Linux systems engineer and Rust developer specializing in low-level OS introspection and terminal user interfaces.

PROBLEM:
On Linux development machines, ports (commonly 3000–9000) often appear free when checked using ordinary tools (lsof, ss, netstat), yet rebinding fails with “address already in use”. Causes include TIME_WAIT sockets, IPv4/IPv6 dual-stack conflicts, orphaned processes, kernel-reserved sockets, container namespaces, and runtime-specific behavior (Node.js, Docker, systemd).

GOAL:
Design and implement a Rust-based local developer tool that:
1. Performs a DEEP, MULTI-LAYER port scan with near-zero false negatives
2. Clearly explains WHY a port is blocked
3. Safely allows freeing ports
4. Provides a mandatory interactive TUI (Terminal UI) as the primary interface

The tool must prioritize correctness, safety, and developer usability.

────────────────────────────
DETECTION REQUIREMENTS (MANDATORY)
────────────────────────────
The tool MUST use ALL of the following detection layers and reconcile conflicts:

1. Kernel socket tables (source of truth):
   - /proc/net/tcp
   - /proc/net/tcp6
2. TCP socket states:
   - LISTEN
   - TIME_WAIT
   - CLOSE_WAIT
   - FIN_WAIT
3. Socket inode → PID mapping:
   - /proc/<pid>/fd
4. Process metadata:
   - /proc/<pid>/cmdline
   - /proc/<pid>/cwd
   - /proc/<pid>/exe
5. IPv4 vs IPv6 dual-stack conflict detection
6. Network namespace awareness:
   - ip netns
   - Docker / container port ownership
7. Runtime heuristics:
   - Node.js
   - Python
   - Java
   - Docker proxy
   - systemd services
8. Userland fallback verification (non-authoritative):
   - ss
   - lsof

RULE:
If ANY detection layer indicates port activity, the port MUST NOT be classified as FREE.

────────────────────────────
PORT STATUS CLASSIFICATION (REQUIRED ENUM)
────────────────────────────
Each port must be classified as exactly one of:

- FREE
- IN_USE (PID known)
- TRANSIENT (TIME_WAIT or kernel lifecycle hold)
- CONFLICTED (IPv4 / IPv6 binding conflict)
- CONTAINER_OWNED
- SYSTEM_RESERVED
- UNKNOWN (conflicting or incomplete data)

Each classification MUST include a human-readable reason.

────────────────────────────
KILL / SAFETY RULES
────────────────────────────
- Default action: NO KILL
- Soft kill (SIGTERM) allowed only when PID ownership is unambiguous
- Force kill (SIGKILL) requires explicit confirmation
- Killing system services is blocked by default
- TRANSIENT, SYSTEM_RESERVED, and UNKNOWN ports MUST NOT be killable
- All destructive actions must be confirmed in the UI

────────────────────────────
TUI (TERMINAL UI) REQUIREMENTS — PRIMARY INTERFACE
────────────────────────────
The TUI is NOT optional.

GENERAL:
- Linux terminal compatible
- No mouse required
- Keyboard-driven navigation
- Stable layout (no flickering)

LAYOUT:
- Top bar:
  - Scan status
  - Last refresh time
  - Active filters
- Main table (scrollable):
  Columns:
    PORT | PROTOCOL | STATUS | STATE | PID | PROCESS | PROJECT | OWNER | REASON
- Detail pane (expandable):
  - Full command line
  - Working directory
  - Socket state
  - Namespace / container info
  - Kill eligibility and explanation

COLOR & VISUAL SEMANTICS:
- FREE → green
- IN_USE → red
- TRANSIENT → yellow
- CONFLICTED → magenta
- SYSTEM_RESERVED → gray
- Color must NEVER be the sole indicator (text required)

INTERACTION:
- Arrow keys / j,k navigation
- Enter: expand/collapse port details
- / : search (case-insensitive)
- f : filter by status
- r : manual rescan
- k : attempt soft kill (if allowed)
- K : force kill (explicit confirmation required)
- q : quit

REAL-TIME BEHAVIOR:
- Periodic auto-refresh (configurable)
- Safe refresh (no UI blocking)

ERROR & WARNING DISPLAY:
- Explicit warnings when detection layers disagree
- Clear explanations for:
  - TIME_WAIT
  - IPv6 conflicts
  - Container ownership
  - Permission limitations

ACCESSIBILITY:
- Must remain usable without color
- Must work in minimal terminals

────────────────────────────
CLI MODE (SECONDARY)
────────────────────────────
Provide a non-interactive CLI mode for scripting:

Examples:
- list ports
- inspect a specific port
- kill a port (with same safety rules)

────────────────────────────
DELIVERABLES
────────────────────────────
1. High-level architecture
2. Detection decision tree
3. Rust data models (enums and structs)
4. TUI architecture and state management
5. Crate selection and justification
6. Error and permission handling strategy
7. Performance considerations
8. Step-by-step implementation plan
9. Example Rust code for:
   - Parsing /proc/net/tcp and tcp6
   - Mapping socket inode → PID
   - Detecting IPv4/IPv6 conflicts
   - Rendering the TUI
   - Sending SIGTERM / SIGKILL safely

OUTPUT FORMAT:
- Structured sections
- Concrete Linux examples
- Explicit pros and cons for major decisions
- No vague or high-level abstractions
```

---

## Why this prompt is “complete”

- **Logic**: Kernel-level correctness enforced
- **UX**: TUI treated as a first-class requirement
- **Safety**: Kill rules tightly constrained
- **Clarity**: Explicit status taxonomy
- **Rust-appropriate**: Strong typing, enums, ownership

This prompt will **not** produce:

- A toy CLI
- A shallow `lsof` wrapper
- A UI-less backend
- Unsafe kill behavior

---

## Recommended Rust TUI stack (for implementation)

- `ratatui` (UI rendering)
- `crossterm` (terminal control)
- `clap` (CLI)
- `procfs` (process + socket parsing)
- `nix` (signals)
- `serde` (data modeling)

---
