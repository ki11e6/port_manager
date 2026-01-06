# **Rust Project Structure**

```
port_manager/                 # Root project
├── Cargo.toml                # Project manifest
├── README.md                 # Overview, installation, usage
├── src/
│   ├── main.rs               # Entry point (CLI/TUI launcher)
│   ├── lib.rs                # Shared library root
│
│   ├── phase0_invariants/    # Phase 0
│   │   ├── mod.rs            # Port status definitions, kill safety matrix
│   │   └── examples.rs       # Example scenarios for invariants
│   │
│   ├── phase1_kernel/        # Phase 1
│   │   ├── mod.rs            # /proc/net parsing, TCP structs
│   │   ├── parser.rs         # Parsing logic
│   │   └── tests.rs          # Unit tests for parsing
│   │
│   ├── phase2_pid_mapping/   # Phase 2
│   │   ├── mod.rs            # Inode → PID mapping
│   │   ├── resolver.rs       # Process resolver logic
│   │   └── tests.rs          # PID mapping tests
│   │
│   ├── phase3_project_attr/  # Phase 3
│   │   ├── mod.rs            # Project attribution
│   │   ├── heuristics.rs     # Heuristic rules
│   │   └── examples.rs       # Example project mapping
│   │
│   ├── phase4_classify/      # Phase 4
│   │   ├── mod.rs            # Port classification engine
│   │   ├── decision_tree.rs  # Decision tree logic
│   │   └── tests.rs          # Classification unit tests
│   │
│   ├── phase5_kill_safety/   # Phase 5
│   │   ├── mod.rs            # Kill eligibility checker
│   │   ├── safety_rules.rs   # Kill rules logic
│   │   └── tests.rs          # Example kill safety scenarios
│   │
│   ├── phase6_tui_design/    # Phase 6
│   │   ├── mod.rs            # TUI state machine definitions
│   │   └── wireframes.rs     # Layout diagrams, interaction flows
│   │
│   ├── phase7_tui_impl/      # Phase 7
│   │   ├── mod.rs            # TUI main logic
│   │   ├── renderer.rs       # Table rendering and event loop
│   │   └── events.rs         # Keyboard input handlers
│   │
│   ├── phase8_cli/           # Phase 8
│   │   ├── mod.rs            # CLI command parser
│   │   ├── commands.rs       # CLI logic (list, inspect, kill)
│   │   └── examples.rs       # CLI usage examples
│   │
│   └── phase9_integration/   # Phase 9
│       ├── mod.rs            # Glue code for integration
│       ├── orchestrator.rs   # Module wiring and refresh logic
│       └── performance.rs    # Caching, throttling, optimization
│
├── tests/                     # End-to-end tests
│   ├── integration.rs
│   └── tui_interaction.rs
│
├── examples/                  # Example commands for users
│   ├── run_tui.rs
│   └── run_cli.rs
│
├── scripts/                   # Optional scripts
│   └── build_and_run.sh
│
└── docs/
    ├── architecture.md        # Module diagram, decision tree
    ├── tui_layout.md          # Wireframes and interaction notes
    └── usage.md               # CLI/TUI usage instructions
```

---

## **Notes on this structure**

1. **Phase-aligned modules**
   Each phase has its own folder. This allows incremental implementation and testing.

2. **Separation of concerns**

   - `phase1_kernel` handles only kernel parsing.
   - `phase2_pid_mapping` handles only inode → PID resolution.
   - TUI and CLI are completely separate.

3. **Shared code**
   Use `lib.rs` for common utilities (colors, logging, constants).

4. **Testing**
   Each phase has `tests.rs` for unit testing. End-to-end tests live in `tests/`.

5. **Documentation**

   - `docs/architecture.md` shows data flow and module dependencies.
   - `docs/tui_layout.md` contains wireframes from Phase 6.

6. **Example scripts**

   - `examples/run_tui.rs` shows how to launch the TUI.
   - `examples/run_cli.rs` shows how to launch CLI commands.

7. **Phase 9 Integration**

   - `phase9_integration/orchestrator.rs` is the entry point for TUI or CLI execution.
   - Performance optimizations like caching live here.

---
