# ⚙️ ARQUITECTURA DEL COMPILADOR UPL+ v2.3.0 (`uplc`)
## Pipeline Nativo C99 (Dragon Book), Auditoría Formal `uplc audit` y WebAssembly

---

### 1. El Pipeline Nativo en C99 (0% Dependencias)

El compilador autónomo `uplc` (100% ANSI C99) procesa el código fuente a través de etapas deterministas:

```mermaid
graph TD
    A["Código Fuente .upl"] --> B["Analizador Léxico: lexer.c / lexer.h"]
    B --> C["Asignador por Bloques: upl_arena.c"]
    C --> D["Parser Pratt y AST: upl_parser.c / upl_ast.c"]
    D --> E["Auditoría Formal: uplc audit (defer LIFO / lock_rank)"]
    E --> F["Motor COMP-3 BCD: runtime/upl_comp3.c"]
    F --> G["Generador C99: upl_codegen.c"]
    G --> H{"Opciones de Salida"}
    H -->|"--emit-c"| I["Código ANSI C99 Estándar"]
    H -->|"Salida Binaria"| J["GCC / Clang -> Binario Nativo o .wasm (807 B)"]
```

1. **Tokenizador Bilingüe (`lexer.c` / `lexer.h`):** Clasifica tokens léxicos con paridad ES/EN (`own`/`propio`, `move`/`mover`, `lock_rank`/`rango_bloqueo`, `shared`/`compartido`, `readonly`/`solo_lectura`), directivas `@` y bloques `embed "c" { ... }` / `asm { ... }`.
2. **Asignador por Arenas (`upl_arena.c`):** Bloques contiguos de 64 KB para el AST con liberación instantánea $O(1)$.
3. **Parser Pratt y Auditor Formal (`upl_parser.c`, `upl_ast.c`):** Valida tipos, precedencia de operadores, cobertura LIFO de `defer`, jerarquía anti-deadlock `lock_rank` e inmutabilidad `shared readonly`.
4. **Generador ANSI C99 y WebAssembly (`upl_codegen.c`):** Emite código C99 estándar compilable a ejecutables nativos Windows/Linux/macOS o módulos `.wasm` ultra-ligeros (ej. núcleo de **807 bytes** en `GH-Bot-Radar`).

---

### 2. Resiliencia Activa: UPL+ frente a Rust y C++

* **El Problema de Rust:** Cuando Rust se enfrenta a un error irrecuperable en producción, invoca `panic!`, mata el proceso y provoca la caída del servicio. Además, en controladores y kernels obliga a usar `unsafe { ... }`.
* **La Solución de UPL+ v2.3.0:**
  1. **Auditoría Formal (`uplc audit`):** Verifica estáticamente que todo recurso `own` tenga liberación `defer` LIFO y que no existan inversiones de `lock_rank`.
  2. **Landing-Pads DVTRGAS-30 (`0xAA30`) y `@snapshot`:** Intercepta alteraciones de memoria y ejecuta **Rollback Atómico** sin colgar el sistema.

---

### 3. Modos de Uso del Compilador CLI (`uplc`)

Accesible directamente mediante `bin/uplc.exe` (Windows), `upl.bat` o `./upl.sh` (Linux/macOS):

* **`uplc audit <archivo.upl>`**: Ejecuta la auditoría formal estática (LIFO `defer`, `lock_rank`, fugas de handles/memoria).
* **`uplc run <archivo.upl>`**: Compila y ejecuta el programa de inmediato.
* **`uplc <archivo.upl> --emit-c -o salida.c`**: Genera el código ANSI C99 correspondiente.
* **`upl_pm verify`**: Verifica la integridad SHA-256 de los 34 módulos certificados.
* **`c2upl <archivo.c>`**: Transpila código C99 existente a sintaxis UPL+.
