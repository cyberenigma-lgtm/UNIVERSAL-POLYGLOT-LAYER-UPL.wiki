# ⚙️ UPL+ v2.3.0 COMPILER ARCHITECTURE (`uplc`)
## Pure C99 Pipeline (Dragon Book), Formal Lifecycle Audit (`uplc audit`) & WebAssembly

---

### 1. The Pure C99 Compilation Pipeline (0% Python Dependencies)

```mermaid
graph TD
    A["Source Code .upl"] --> B["Bilingual Lexer: lexer.c / lexer.h"]
    B --> C["Arena Allocator: upl_arena.c"]
    C --> D["Pratt Parser & AST: upl_parser.c / upl_ast.c"]
    D --> E["Formal Auditor: uplc audit (defer LIFO / lock_rank)"]
    E --> F["COMP-3 BCD Engine: runtime/upl_comp3.c"]
    F --> G["C99 Codegen: upl_codegen.c"]
    G --> H{"Output Options"}
    H -->|"--emit-c"| I["Standard ANSI C99 Source"]
    H -->|"Binary Output"| J["GCC / Clang -> Native Binary or .wasm (807 B)"]
```

1. **Bilingual Lexer (`lexer.c` / `lexer.h`):** Tokenizes source characters with full ES/EN parity (`own`/`propio`, `move`/`mover`, `lock_rank`/`rango_bloqueo`, `shared`/`compartido`, `readonly`/`solo_lectura`), `@` directives, and `embed "c" { ... }` / `asm { ... }` blocks.
2. **Arena Allocator (`upl_arena.c`):** 64 KB contiguous memory blocks for the AST with instant $O(1)$ teardown.
3. **Pratt Parser & Formal Auditor (`upl_parser.c`, `upl_ast.c`):** Enforces static types, operator precedence, LIFO `defer` coverage, `lock_rank` deadlock prevention, and `shared readonly` immutability.
4. **C99 & WebAssembly Codegen (`upl_codegen.c`):** Emits clean ANSI C99 targeting native Windows/Linux/macOS binaries or ultra-lightweight `.wasm` modules (e.g., **807-byte** `GH-Bot-Radar` core).

---

### 2. Resilience: UPL+ v2.3.0 vs. Rust and C++

| Feature | Rust | UPL+ v2.3.0 (Universal Polyglot Layer Plus) |
|---|---|---|
| **Driver / Bare-Metal Code** | Forces `unsafe { ... }`, abandoning safety guarantees. | First-class `@baremetal` with hardware Landing-Pads & `own`/`defer` checks. |
| **Response to Unexpected Faults** | Executes `panic!`, aborts the process, or crashes the machine. | **Self-Healing & Static Audit:** `uplc audit` prevents leaks/deadlocks; `@snapshot` rolls back faults in nanoseconds. |
| **Critical Math Accuracy** | IEEE 754 floats subject to precision loss. | **NeuroCOBOL (`comp3`):** Exact decimal BCD arithmetic sealed with `0x4A4D4D43`. |
| **WebAssembly Footprint** | Heavy stdlib overhead unless stripped manually. | **807-byte** zero-dependency `.wasm` core (`GH-Bot-Radar`). |
