# Estructura y Módulos — UPL+ `v3.0.0`

## Estructura del repositorio

```text
UNIVERSAL-POLYGLOT-LAYER-UPL/
├── bin/                      # uplc.exe, upl_lsp.exe, upl_pm.exe, c2upl.exe, upl_supervisor.exe
├── compiler/
│   ├── lexer.h / lexer.c     # Lexer UTF-8 multilingüe (13 idiomas)
│   ├── upl_arena.h / .c      # Asignador de arena para AST
│   ├── upl_ast.h / .c        # Definición de nodos AST (line, column)
│   ├── upl_parser.h / .c     # Parser recursivo + Pratt + guarda anti-bucle infinito
│   ├── upl_sema.h / .c       # Tabla de símbolos, tipos, inmutabilidad y AST_EXPR_ASSIGN
│   ├── upl_codegen.h / .c    # Backend C99 con #line, defer LIFO y --emit-header
│   └── main.c                # CLI unificado e ingesta políglota (20+ lenguajes)
├── tools/
│   ├── upl_lsp.c             # Servidor LSP JSON-RPC 2.0 (stdin/stdout)
│   ├── upl_pm.c              # Gestor de paquetes SHA-256 (v3.0.0)
│   └── c2upl.c               # Transpilador inverso C99 → UPL+
├── modules/std/              # 23 módulos estándar sin dependencias externas
├── extensions/upl-vscode/    # Extensión IDE (v3.1.0 con extension.js LSP)
├── docs/                     # Manual, Dosier técnico, Language Reference e i18n (13 idiomas)
├── tests/                    # Suites de verificación y stress tests
├── test.bat                  # Suite maestra (8/8 suites)
└── upl.lock                  # Manifiesto SHA-256 (26/26 módulos certificados)
```

## Biblioteca estándar (`modules/std/` — 23 archivos `.upl`)

- **Estructuras y memoria:** `str`, `vec`, `dict`, `option`, `result`, `ring`, `slab`, `memory`.
- **Sistema y concurrencia:** `io`, `fs`, `time`, `log`, `cli`, `threads`, `sync`, `channel`.
- **Red, datos y cálculo:** `net`, `http`, `json`, `regex`, `crypto`, `math`, `tensor`.

## Verificación de calidad (`v3.0.0`)

- `cmd /c test.bat` → **`8/8` suites pasadas (`0` fallos)** y **`26/26` módulos SHA-256**.
- `NeuroOS-Pure-UPL` (SO) → **`41/41` archivos `.upl` verificados (`0` fallos)**.
- Auditoría de estrés sobre **200 archivos `.upl`** → **`0` cuelgues (`HANG`)**.
- Compilación `gcc -O2 -Wall -Wextra` → **`0` warnings** en `uplc.exe` y `upl_lsp.exe`.
