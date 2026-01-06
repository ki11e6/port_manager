Perfect. Here’s a **phase-by-phase prompt template table** you can reuse with AI. Each row represents **one phase**, includes placeholders for inputs, outputs, and instructions. You just fill in any previous phase results as needed. This lets you **incrementally build the project** without rewriting the prompt every time.

---

# **Reusable Phase-by-Phase Prompt Template Table**

| Phase | Purpose                       | Inputs / Context   | Task / Instruction                                                                                                                    | Expected Output                                                                                   | Notes / Placeholders                          |
| ----- | ----------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| 0     | Define scope & invariants     | None               | Define port status taxonomy (FREE, IN_USE, etc.), kill rules (soft/force), OS assumptions, IPv4/IPv6, TIME_WAIT, containers           | Port definitions, kill safety matrix, example cases                                               | N/A                                           |
| 1     | Kernel & socket discovery     | None or OS info    | Parse `/proc/net/tcp` and `/proc/net/tcp6`; detect TCP states; IPv4/IPv6 bindings; fallback with `ss`                                 | Rust structs/enums for sockets; parsing code; example parsed sockets                              | Use OS assumptions from Phase 0               |
| 2     | Socket → Process mapping      | Phase 1 results    | Map socket inode → PID; extract cmdline, cwd, exe; handle zombies/permission issues                                                   | Rust code for mapping; error classification; examples                                             | Input: socket structs from Phase 1            |
| 3     | Process → Project attribution | Phase 2 results    | Detect runtime (Node, Python, Java, Docker); infer project path; assign confidence                                                    | Rust structs for process → project; heuristics; example mappings                                  | Input: process info from Phase 2              |
| 4     | Port classification engine    | Phase 1–3 results  | Assign status enum to each port; human-readable reason; resolve conflicts between detection layers                                    | Rust enums, classification functions, decision tree; example classifications                      | Input: combined socket, PID, project data     |
| 5     | Kill safety policy            | Phase 4 results    | Implement rules for soft kill / force kill; block unsafe ports; provide warnings                                                      | Rust module for kill eligibility; rules table; example usage                                      | Input: classification results                 |
| 6     | TUI design                    | Phases 0–5 results | Layout design: top bar, table, detail pane; interaction keys; colors; accessibility; refresh                                          | Wireframe diagram; TUI state machine; interaction flows                                           | Placeholders: refresh interval, table columns |
| 7     | TUI implementation            | Phase 6 design     | Implement TUI using `ratatui` + `crossterm`; handle event loop, table, detail pane, filters, navigation, integration with kill safety | Rust TUI modules; event handlers; rendering code; integrated with classification and kill modules | Input: TUI design + phase 5 modules           |
| 8     | CLI mode                      | Phases 0–5 results | Implement non-interactive CLI for scripting; commands: list, inspect, kill; safety rules                                              | Rust CLI modules; command examples; integration                                                   | Input: classification + kill safety modules   |
| 9     | Integration & performance     | Phases 1–8 results | Integrate all modules; caching, refresh throttling; error handling; test cases; optimize speed/memory                                 | Final project structure; integration diagram; test results; performance notes                     | Input: all previous phases                    |

---

## ✅ How to use this template:

1. **Fill in “Inputs / Context”** with actual outputs from previous phases.
2. **Paste “Task / Instruction”** into the AI prompt.
3. **Ask AI to produce “Expected Output”**.
4. **Iterate phase-by-phase**; do **not** skip phases.
5. **Store outputs from each phase**; they become inputs for the next.

---

### Optional Enhancements

- Add a column **“Confidence Level / Verification”** for testing outputs.
- Add a column **“Edge Cases”** to enforce deep scan checks (TIME_WAIT, orphan sockets, Docker).
- Add a column **“Crates / Dependencies”** for Rust implementation.

---
