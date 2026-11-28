# 🚀 UPL+ v2.3.0 — 30-SECOND QUICKSTART GUIDE
## Sovereign Systems & Tier-1 Upstream Verification Edition

Welcome to the official documentation of **UPL+ (Universal Polyglot Layer Plus) v2.3.0**. UPL+ is a standalone, deterministic systems programming language with a **100% pure C99 native compiler (`uplc`)**, formal lifecycle auditing (`uplc audit`), and zero-dependency WebAssembly compilation.

---

### 🌟 Key Capabilities in v2.3.0

1. **Formal Lifecycle Audit (`uplc audit`):** Deterministic static verification of LIFO `defer` coverage, `lock_rank` deadlock prevention, `own`/`move` ownership, and `shared readonly` immutability (**0 memory & handle leaks**).
2. **Ultra-Lightweight WebAssembly (`.wasm`):** Proven in production with the **807-byte** zero-dependency core of [**GH-Bot-Radar**](https://cyberenigma-lgtm.github.io/gh-bot-radar/).
3. **Empirical Validation Suite (15 Real-World Cases):** Verified audits and surgical patches for `microsoft/PowerToys` and `dotnet/runtime` in [`Proyectos_en_Revision/`](https://github.com/cyberenigma-lgtm/UNIVERSAL-POLYGLOT-LAYER-UPL/tree/main/Proyectos_en_Revision).
4. **Exact Decimal Math (`comp3`) & Bilingual Parity (ES / EN):** Native BCD packed decimals plus full Spanish/English keyword parity.

---

### ⚡ 30-Second Multiplatform Quickstart (`examples/quickstart_30s.upl`)

Run a 250-cycle Win32 `CreateEventW`/`CloseHandle` (or POSIX `/dev/null` FD) stress test and verify `delta = 0` leaked handles:

```bash
# 1. Run formal static lifecycle audit
./bin/uplc.exe audit examples/quickstart_30s.upl

# 2. Compile and execute natively (Windows or Linux/macOS)
./bin/uplc.exe run examples/quickstart_30s.upl

# 3. Emit standard ANSI C99
./bin/uplc.exe examples/quickstart_30s.upl --emit-c -o output.c

# 4. Run full 8/8 verification suite
./test.bat   # Windows
./test.sh    # Linux / macOS
```
