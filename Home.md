# 🛡️ PORTAL OFICIAL DE LA WIKI: LENGUAJE DE PROGRAMACIÓN UPL+ v2.3.0
## Universal Polyglot Layer Plus (UPL+) — Sovereign Systems & Tier-1 Upstream Verification Edition
### Standalone Deterministic Systems Programming Language & Pure C99 Native Toolchain

Bienvenido a la Wiki Oficial de **UPL+ (Universal Polyglot Layer Plus)** — **v2.3.0**. Este espacio contiene toda la documentación técnica, manuales de referencia, arquitectura del compilador nativo `uplc` (0% dependencias Python) y guías prácticas del lenguaje soberano para sistemas críticos.

---

## 💎 Novedades de UPL+ v2.3.0

1. **Auditoría Formal de Ciclo de Vida (`uplc audit`):** Verificación determinista de cobertura `defer` LIFO, jerarquía anti-deadlock (`lock_rank`), propiedad lineal (`own`/`move`) e inmutabilidad (`shared readonly`) para garantizar **0 memory & handle leaks**.
2. **Compilación Ultra-Ligera a WebAssembly (`.wasm`):** Demostrada en producción con el núcleo de **807 bytes** sin dependencias de [**GH-Bot-Radar**](https://cyberenigma-lgtm.github.io/gh-bot-radar/).
3. **Suite de Validación Empírica (15 Casos Reales):** Auditorías verificadas sobre runtimes y aplicaciones críticas (`microsoft/PowerToys`, `dotnet/runtime`) documentadas en [`Proyectos_en_Revision/`](https://github.com/cyberenigma-lgtm/UNIVERSAL-POLYGLOT-LAYER-UPL/tree/main/Proyectos_en_Revision).
4. **Quickstart Multiplataforma (`examples/quickstart_30s.upl`):** Prueba de estrés de 250 ciclos Win32/POSIX con `delta = 0` descriptores fugados.
5. **Aritmética Exacta NeuroCOBOL (`comp3`) y Soberanía Bilingüe (ES / EN):** Tipos decimales BCD sin errores de redondeo IEEE 754 y paridad nativa completa entre español e inglés (`funcion`/`fn`, `propio`/`own`, `posponer`/`defer`).

---

## ⚡ Comandos Rápidos del Compilador Nativo (`uplc`)

```bash
# Auditar ciclo de vida (defer LIFO, fugas de handles/memoria)
./bin/uplc.exe audit examples/quickstart_30s.upl

# Compilar y ejecutar el Quickstart multiplataforma (delta = 0)
./bin/uplc.exe run examples/quickstart_30s.upl

# Emitir código ANSI C99 estándar
./bin/uplc.exe examples/quickstart_30s.upl --emit-c -o salida.c

# Verificar integridad SHA-256 de los 34 módulos certificados
./bin/upl_pm.exe verify

# Ejecutar la suite completa (8/8 suites PASS en Windows y Linux)
./test.bat   # Windows
./test.sh    # Linux / macOS
```

---

## 🆕 Novedades UPL+ v3.0.0

* [[📘 Manual Completo v3.0.0|Manual-Completo-v3]]: Manual oficial en 6 bloques (Identidad, Puesta en marcha, UPL Core, Absorción políglota, Biblioteca estándar y Arquitecturas reales).
* [[⚡ Comandos y Uso v3.0.0|Comandos-y-Uso-v3]]: Referencia completa de `uplc`, `upl_pm`, `upl_lsp`, `c2upl`, flags y depuración con `#line`.
* [[🏗️ Estructura y Módulos v3.0.0|Estructura-y-Modulos-v3]]: Arquitectura del compilador (`compiler/`), herramientas (`tools/`), extensión VS Code y los 23 módulos estándar (`modules/std/`).
* [[📋 Dosier Técnico v3.0.0|Dosier-Tecnico-v3]]: Comparativa técnica `v2.x → v3.0.0`, inventario de cambios y verificación.
* [[📖 Referencia del Lenguaje v3.0.0|Referencia-del-Lenguaje-v3]]: Guía rápida de sintaxis canónica UPL Core.

---

## 🗺️ Mapa de Navegación de la Wiki

### 🇪🇸 Documentación en Español
* [[💻 Lenguajes de Programación Soportados|Lenguajes-de-Programacion-Soportados]]: Guía maestra de interoperabilidad con más de 30 lenguajes (C, C++, Rust, Zig, Python, Go, Java, COBOL, etc.).
* [[🗣️ Los 57 Idiomas del Compilador|Lenguajes-Soportados]]: Catálogo completo de soberanía lingüística y diagnóstico en 57 idiomas naturales.
* [[Sintaxis y Gramática Oficial|Sintaxis-y-Gramatica]]: Palabras clave, tipos primitivos, `comp3`, punteros, arrays y directivas de silicio.
* [[Compilador y Arquitectura|Compilador-y-Arquitectura]]: Pipeline del compilador `uplc`, AST tipado, generador C99 y Ensamblador x86_64 Bare-Metal.
* [[Diccionario de Errores Multi-SO|Diccionario-de-Errores]]: Resolución de fallos en Windows, Linux y CPU en 57 idiomas.
* [[Galería de Ejemplos|Galeria-de-Ejemplos]]: Programas prácticos en código `.upl`.
* [[Manifiesto Soberano|Manifiesto-Soberano]]: Filosofía y visión técnica del lenguaje para el siglo XXI.

### 🇬🇧 English Documentation
* [[💻 Supported Programming Languages|Supported-Programming-Languages]]: Master interoperability guide for 30+ languages (C, C++, Rust, Zig, Python, Go, Java, COBOL, etc.).
* [[🗣️ The 57 World Languages|Supported-Languages]]: Full linguistic sovereignty and diagnostic catalog in 57 natural languages.
* [[Quickstart Guide|Quickstart-English]]: Getting started with UPL toolchain.
* [[Syntax & Grammar Specification|Syntax-and-Grammar]]: Keywords, types, and directives reference.
* [[Compiler Architecture|Compiler-Architecture]]: The 4-stage compilation pipeline and dual-backends.
* [[Multi-OS Error Dictionary|Error-Dictionary]]: Real-time diagnostic decoding across 57 languages.
* [[Examples Gallery|Examples-Gallery]]: Practical bare-metal and exact math implementations.

---

## 📜 Certificación y Propiedad Intelectual
* **Amparo Legal:** Obra registrada y protegida en **SafeCreative**.
* **Continuidad Registral:** Este compilador, gramática, wiki y especificaciones técnicas constituyen la actualización evolutiva oficial de la misma unidad de obra registrada.
