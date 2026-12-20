# Revision history for huaben, stdlib, and tihua

## 0.2.0 (2026-12-20)

### Breaking Changes & Refactor

* **Refactored Capability Security Model**: Deprecated the legacy coarse-grained capability tag (`Caps`) mechanism in favor of fine-grained permission control and static dependency-graph inference based on canonical host capability paths (e.g., `os.fs.readFile`, `my.com.*`).
* **Unified Engine Configuration Entry**: Consolidated compile-time and runtime resource budgets into `EngineConfig` (`CompileLimits` + `RuntimeLimits`), decoupling the parser from external extension function tables and routing all native extensions and precompiled modules solely through `ExtensionBundle`.
* **Reorganized Module Layering**: Restructured and split module layering across the codebase for clearer architectural boundaries.
* **Removed `brand` `validate` Hook (ADR-006)**: Removed the `validate` hook from `brand` definitions, enabling `brand` mark constants to be declared directly in top-level `def` bindings.

### Bug Fixes

* **Fixed Top-Level Module Initialization Side-Effect Escape (ADR-003)**: Resolved an issue where top-level `def` bindings permitted arbitrary function calls, violating zero-side-effect `import` guarantees. Top-level `def` bindings are now strictly restricted to literals, pure string interpolations, lambda closures, nominal type seals (`brand`), and pure microkernel built-in functions.

### Features

* **Algebraic Data Types & Pattern Matching (ADR-006)**: Added the `data` keyword for defining algebraic data types (ADTs) alongside `match ... end` syntax for pattern matching.
* **Sequence Expression (`;`)**: Added semicolon sequence expressions for concise sequential side-effect orchestration (right-associative, lowest precedence, returning the evaluated result of the final expression).
* **Controlled Local Mutable State Primitives (ADR-002)**: Introduced `hb.region`, `hb.cell`, and `hb.atom` microkernel primitives, enabling safe mutable state updates within lexically scoped `Region` lifetimes.
* **In-Language Dual-Layer Dynamic Capability Sandbox (`jail`, ADR-005)**:
  * Added support for `allow_all` and `deny_all` modes, canonical capability path allowlists/denylists, pure static scalar `where` argument predicates (`oneOf`, `noneOf`, `startsWith`, `endsWith`, `notContains`), and session-scoped `grant` capability attenuation tokens.
  * Implemented monotonic tightening across nested `jail` blocks, lexical closure capture against sandbox escape, and cross-file dual-span source highlighting for policy violation diagnostics.
* **Coroutine Module Scaffolding**: Added the `hb.coro` kernel module and core primitive placeholders (`spawn`, `yield`, `join`, `isDone`, `self`).
* **CLI Static Capability Audit (`--audit`)**: Added a `--audit` flag to `tihua` to statically scan and report all external host native functions required by an entry script's dependency graph without executing any runtime code (experimental debugging feature; output format subject to change).


## 0.1.1 (2026-12-11)

### Features

* stdlib (std/os): Add isFile and isDir functions.
* stdlib (std/string): Add padLeft, padRight, and repeat functions.
* Syntax: Add the logical NOT operator (!) for boolean negation.

### Bug Fixes

* Runtime (hb.str): Wrap strings inside container types with raw string delimiters during stringification.
* Parser: Fix unary minus (-) operator precedence where expressions like f -1 were misparsed as binary subtraction (f - 1), by checking for adjacent numeric literals and adjusting expression precedence.

## 0.1.0 (2026-12-08)

• Initial release.
