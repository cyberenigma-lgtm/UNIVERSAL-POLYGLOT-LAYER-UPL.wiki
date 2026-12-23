# Comandos y Uso — UPL+ `v3.0.0`

Guía práctica de todos los comandos del compilador `uplc`, el gestor `upl_pm`, el servidor LSP `upl_lsp` y la extensión de VS Code / Antigravity (`upl-lang-3.1.0.vsix`).

## 1. Crear y ejecutar un proyecto

```bash
uplc new mi_proyecto            # Alias de init: crea src/main.upl, modules/, tests/, upl.json y .gitignore
uplc check mi_proyecto/src/main.upl
uplc run mi_proyecto/src/main.upl
```

## 2. Subcomandos de `uplc`

| Comando | Descripción |
|---|---|
| `uplc new <dir>` / `uplc init <dir>` | Inicializa la estructura estándar de proyecto |
| `uplc run <archivo.upl>` | Compila y ejecuta en un solo paso |
| `uplc check <archivo.upl>` | Verifica léxico, sintaxis y semántica (`upl_sema.c`) |
| `uplc fmt <archivo.upl> [-w]` | Formatea código fuente |
| `uplc repl` | Consola interactiva |
| `uplc audit <archivo.upl>` | Auditoría estática |
| `uplc test` | Ejecuta la suite de pruebas |
| `uplc stats <archivo.upl>` | Estadísticas de código (omite bloques raw) |
| `uplc languages` | Lista los idiomas léxicos soportados (13 en UTF-8) |
| `uplc list` | Lista módulos disponibles |
| `uplc doctor` | Verifica compilador y entorno |
| `uplc --emit-c <archivo.upl>` | Emite C99 nativo con directivas `#line` para GDB/LLDB/VS Code |
| `uplc --emit-header <archivo.upl> -o mod.h` | Emite cabecera C/C++ con `#ifndef` y `extern "C"` |
| `uplc --allow-sema-errors ...` | Omite el bloqueo estricto de `upl_sema.c` en migraciones |

## 3. Gestor de módulos (`upl_pm`)

```bash
upl_pm verify    # Comprueba las firmas SHA-256 de los 26 módulos en upl.lock
```

## 4. Servidor LSP (`upl_lsp.exe`) y Extensión IDE (`upl-lang-3.1.0.vsix`)

`upl_lsp.exe` implementa JSON-RPC 2.0 sobre `stdin/stdout`:
- `initialize`, `shutdown`, `exit`
- `textDocument/didOpen`, `textDocument/didChange` → `textDocument/publishDiagnostics`
- `textDocument/completion` (palabras clave, tipos y módulos `std/*`)
- `textDocument/hover`
- Límite de seguridad `UPL_LSP_MAX_MSG = 4 MB` en `Content-Length` y lectura segura en bucle.

La extensión **`extensions/upl-vscode/upl-lang-3.1.0.vsix`** (cliente LSP sin dependencias en `extension.js`) añade estos comandos a `Ctrl+Shift+P`:
- `UPL+: Verificar archivo (uplc check)`
- `UPL+: Compilar y ejecutar (uplc run)`
- `UPL+: Emitir cabecera C/C++ (--emit-header)`
- `UPL+: Nuevo proyecto (uplc new)`
