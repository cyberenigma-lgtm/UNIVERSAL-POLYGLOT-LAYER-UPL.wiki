# 🛡️ PORTAL OFICIAL DE LA WIKI: LENGUAJE DE PROGRAMACIÓN UPL
## Universal Polyglot Layer (UPL) — Un Lenguaje de Programación Avanzado Totalmente Nuevo
### Standalone Sovereign Systems Programming Language & Toolchain

Bienvenido a la Wiki Oficial de **UPL (Universal Polyglot Layer)**. Este espacio contiene toda la documentación técnica, manuales de referencia, arquitectura del compilador y guías prácticas del nuevo lenguaje soberano para sistemas críticos.

---

## 💎 ¿Qué es UPL y por qué es un Lenguaje Totalmente Nuevo?

UPL ha evolucionado más allá de una capa de interoperabilidad: es un **lenguaje de programación de sistemas autónomo, independiente y de primera clase**, creado para resolver de raíz las vulnerabilidades estructurales del software moderno:

1. **Supera la fragilidad de C y C++:** Elimina los desbordamientos de búfer mediante **Landing-Pads en silicio** y verificación de paridad canónica (`0xAA30`).
2. **Supera el bloqueo destructivo de Rust:** Frente a un fallo crítico, Rust ejecuta `panic!`, abortando el proceso o tirando el kernel. UPL introduce **Puntos de Control Atómicos (`@snapshot`) y Auto-Sanación**, restaurando el estado válido en nanosegundos sin caída de servicio.
3. **Aritmética Exacta NeuroCOBOL (`comp3`):** Tipos nativos decimales empaquetados en BCD con sello de autoridad `0x4A4D4D43`, eliminando los errores de redondeo de coma flotante de IEEE 754 en finanzas y computación crítica.
4. **Soberanía Bilingüe Real (Español / Inglés):** Primer lenguaje en el mundo con paridad nativa completa para programar en tu idioma (`funcion`, `sea`, `mutable`, `estructura`, `si`, `retornar` o `fn`, `let`, `mut`, `struct`, `if`, `return`).
5. **Diagnóstico Multi-SO en 57 Idiomas:** Motor inteligente que traduce códigos de error NTSTATUS de Windows, señales POSIX de Linux y excepciones de CPU x86_64.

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

## ⚡ Comandos Rápidos del Compilador

```bash
# Compilar y ejecutar un programa UPL al instante
python upl.py run examples/ejemplo_soberano.upl

# Compilar a código C99 optimizado
python upl.py build examples/ejemplo_soberano.upl -t c -o salida.c

# Compilar a Ensamblador x86_64 Long Mode (Ring 0 / Bare-Metal)
python upl.py build examples/ejemplo_soberano.upl -t asm --baremetal -o salida.asm

# Iniciar la Consola Interactiva Avanzada (REPL)
python upl.py repl

# Diagnosticar un código de error de Windows o CPU en tu idioma
python upl.py diag 0xC0000005 -l es
```

---

## 📜 Certificación y Propiedad Intelectual
* **Amparo Legal:** Obra registrada y protegida en **SafeCreative**.
* **Continuidad Registral:** Este compilador, gramática, wiki y especificaciones técnicas constituyen la actualización evolutiva oficial de la misma unidad de obra registrada.
