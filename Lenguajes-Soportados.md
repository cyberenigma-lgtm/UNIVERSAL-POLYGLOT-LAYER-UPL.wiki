# 🌍 CATÁLOGO UNIVERSAL DE LENGUAJES SOPORTADOS POR UPL
## Programación Políglota y Soberanía Lingüística en 57 Idiomas

UPL es el único ecosistema en el mundo que unifica dos mundos lingüísticos:
1. **Lenguajes de Programación:** Más de **30 lenguajes** integrados mediante compilación nativa, pasarela C-ABI, incrustación directa (`embed <lang> { }`) y ensamblador inline (`asm { }`).
2. **Idiomas Naturales del Planeta:** Localización, diagnóstico y compilación nativa en **57 idiomas humanos** de los cinco continentes.

---

## 💻 1. Lenguajes de Programación Soportados por Tier

| Tier | Categoría | Lenguajes | Características de Integración |
|:---:|---|---|---|
| **Tier 0** | **Sistemas y Silicio Directo** | **UPL (Nativo)**, **Ensamblador x86_64**, **C (C89 a C23)**, **C++ (C++11 a C++23)**, **Rust**, **Zig** | Generación de código de silicio puro, punteros crudos (`*u32`), inlining y modo `@baremetal` sin runtime. |
| **Tier 1** | **Alto Rendimiento y Empresa** | **Go**, **Java**, **C# (.NET)**, **Swift**, **Kotlin** | Interoperabilidad dinámica (`.dll` / `.so`), FFI sin overhead y buffers zero-copy. |
| **Tier 2** | **Scripting y Conectividad** | **Python**, **JavaScript / TypeScript**, **Lua**, **Ruby**, **PHP**, **Perl**, **Bash / PowerShell** | Incrustación directa `embed <lang> { }` y puente bidireccional de datos. |
| **Tier 3** | **Científico, IA y Matemáticas** | **Julia**, **Mojo**, **R**, **MATLAB / Octave** | Aceleración vectorial DVTRGAS-30 a **52.80 GB/s** y memoria contigua. |
| **Tier 4** | **Financiero y Misión Crítica** | **COBOL (NeuroCOBOL COMP-3)**, **Fortran**, **Ada**, **BASIC** | Tipos exactos BCD con sello `0x4A4D4D43`, eliminando errores de redondeo IEEE 754. |
| **Tier 5** | **Funcionales y Concurrentes** | **Haskell**, **Elixir**, **Erlang**, **Lisp / Scheme**, **OCaml**, **Clojure** | Mapeo de funciones puras (`@pure`), inmutabilidad estricta por defecto y concurrencia soberana. |
| **Tier 6** | **Modernos y Emergentes** | **Nim**, **Crystal**, **D**, **V** | Transpilación y enlace estático C99 de alto rendimiento. |

---

## 🗣️ 2. Los 57 Idiomas Naturales del Compilador UPL

El compilador `uplc` y su motor de diagnóstico traducen y decodifican errores de Windows, Linux y CPU en **57 idiomas**:

| # | Código | Idioma | Nombre Nativo | Región Principal |
|:---:|:---:|---|---|---|
| 1 | `es` | Español | Español / Castellano | España, Hispanoamérica |
| 2 | `en` | Inglés | English | Global, Internacional |
| 3 | `fr` | Francés | Français | Francia, Canadá, África |
| 4 | `de` | Alemán | Deutsch | Alemania, Austria, Suiza |
| 5 | `ru` | Ruso | Русский | Rusia, Eurasia |
| 6 | `zh` | Chino Mandarín | 中文 (简体) | China, Taiwán, Singapur |
| 7 | `ja` | Japonés | 日本語 | Japón |
| 8 | `ko` | Coreano | 한국어 | Corea del Sur |
| 9 | `pt` | Portugués | Português | Portugal, Brasil, Angola |
| 10 | `it` | Italiano | Italiano | Italia, Suiza |
| 11 | `ar` | Árabe | العربية | Medio Oriente, Norte de África |
| 12 | `hi` | Hindi | हिन्दी | India |
| 13 | `bn` | Bengalí | বাংলা | Bangladés, India |
| 14 | `vi` | Vietnamita | Tiếng Việt | Vietnam |
| 15 | `tr` | Turco | Türkçe | Turquía, Chipre |
| 16 | `pl` | Polaco | Polski | Polonia |
| 17 | `nl` | Neerlandés | Nederlands | Países Bajos, Bélgica |
| 18 | `id` | Indonesio | Bahasa Indonesia | Indonesia |
| 19 | `ms` | Malayo | Bahasa Melayu | Malasia, Brunéi |
| 20 | `sv` | Sueco | Svenska | Suecia, Finlandia |
| 21 | `no` | Noruego | Norsk | Noruega |
| 22 | `fi` | Finés | Suomi | Finlandia |
| 23 | `el` | Griego | Ελληνικά | Grecia, Chipre |
| 24 | `he` | Hebreo | עברית | Israel |
| 25 | `fa` | Persa (Farsi) | فارسی | Irán, Afganistán |
| 26 | `th` | Tailandés | ไทย | Tailandia |
| 27 | `tl` | Tagalo / Filipino | Wikang Tagalog | Filipinas |
| 28 | `uk` | Ucraniano | Українська | Ucrania |
| 29 | `ro` | Rumano | Română | Rumania, Moldavia |
| 30 | `ca` | Catalán | Català | España (Cataluña, Valencia, Baleares) |
| 31 | `eu` | Euskera | Euskara | España / Francia (País Vasco) |
| 32 | `gl` | Gallego | Galego | España (Galicia) |
| 33 | `nah`| Náhuatl | Nāhuatlahtōlli | México |
| 34 | `qu` | Quechua | Runa Simi | Perú, Bolivia, Ecuador |
| 35 | `ay` | Aimara | Aymar Aru | Bolivia, Perú, Chile |
| 36 | `sw` | Suajili | Kiswahili | Kenia, Tanzania, Uganda |
| 37 | `yo` | Yoruba | Èdè Yorùbá | Nigeria, Benín |
| 38 | `ig` | Igbo | Asụsụ Igbo | Nigeria |
| 39 | `ha` | Hausa | Harshen Hausa | Nigeria, Níger, Ghana |
| 40 | `zu` | Zulú | isiZulu | Sudáfrica |
| 41 | `af` | Afrikáans | Afrikaans | Sudáfrica, Namibia |
| 42 | `am` | Amhárico | አማርኛ | Etiopía |
| 43 | `ga` | Irlandés | Gaeilge | Irlanda |
| 44 | `jv` | Javanés | Basa Jawa | Indonesia (Java) |
| 45 | `su` | Sondanés | Basa Sunda | Indonesia (Sonda) |
| 46 | `ta` | Tamil | தமிழ் | India, Sri Lanka, Singapur |
| 47 | `te` | Telugu | తెలుగు | India |
| 48 | `tpi`| Tok Pisin | Tok Pisin | Papúa Nueva Guinea |
| 49 | `mi` | Maorí | Te Reo Māori | Nueva Zelanda |
| 50 | `ber`| Bereber | Tamaziɣt | Marruecos, Argelia |
| 51 | `ak` | Akan / Twi | Twi / Akan | Ghana |
| 52 | `yue`| Cantonés | 粵語 (廣東話) | Hong Kong, Macao, Cantón |
| 53 | `es_ar`| Español Rioplatense | Español de Argentina | Argentina, Uruguay |
| 54 | `es_mx`| Español Mexicano | Español de México | México |
| 55 | `fr_be`| Francés Belga | Français de Belgique | Bélgica |
| 56 | `en_sc`| Escocés | Scots English | Escocia |
| 57 | `may`| Maya Yucateco | Maaya t'aan | México, Guatemala |

---

## ⚡ Comandos para Usar Idiomas en UPL

```bash
# Diagnosticar un código en Japonés
upl diag 0xC0000005 -l ja

# Compilar con mensajes en Alemán
upl build app.upl -t c -l de

# Entrar al REPL en Náhuatl
upl repl -l nah
```
