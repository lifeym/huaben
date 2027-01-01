# Revision history for huaben, stdlib, and tihua

## 0.3.0 (2027-01-01)

### ⚠️ Breaking Changes

* **Binary-First & Scoped Networking (`os/net`)**:
  * Renamed `os.net.listen` and `connect` to `tcpListen` (returning `{ fd, port }`) and `tcpConnect`, requiring an explicit `ResScope` (`hb.res.with`) to guarantee deterministic socket cleanup.
  * Sealed socket descriptors as unforgeable `Socket` branded values to prevent integer handle guessing; `read`, `write`, and `writeAll` now operate natively on `Bytes` buffers.
* **Process & Environment API Renames**:
  * Renamed `os.process.exec` to `os.process.capture` (piped output capture) and introduced TTY-attached `os.process.run`.
  * Renamed `os.env.getVar` and `os.env.getVarOr` to `os.env.get` and `os.env.getOr`.
* **Base64 Relocation**: Moved `base64Encode` and `base64Decode` from `std/hash` to `std/bytes` (`toBase64` / `fromBase64`) operating directly on `Bytes`.

### ✨ Features

* **First-Class `Bytes` & Binary Pattern Matching**:
  * Added the immutable `Bytes` value type alongside `%[ 0x89, 'PNG', 0x0D, 0x0A ]` byte array literals, `0x` hexadecimal and `0b` binary integer literals, `hb.bytes.*` zero-copy primitives, and `os.fs.readBytes` / `writeBytes`.
  * Added backtrack-free binary slice pattern matching (`%[ 0x01, cmd, ..payload ]`), `std/bytes` (native Hex/Base64 codecs and big/little-endian integer readers/writers), and strict UTF-8 validation at source load boundaries (`LE001`).
* **Deterministic String Affix Pattern Matching**:
  * Added non-overlapping prefix, suffix, and circumfix string destructuring in `match ... end` (`'Bearer ' <> tok`, `base <> '.hb'`, `'[' <> body <> ']'`).
* **Deterministic Resource Scopes & Structured Exceptions**:
  * Added `hb.res.with` (`ResScope`) for guaranteed resource cleanup across exceptions and sandbox traps, plus opaque `HostBrand` handle sealing in the FFI layer.
* **Tail-Call Optimization (TCO) & Runtime Resource Guards**:
  * Implemented O(1)-space trampoline TCO with configurable tail trace limits (`rlMaxTailTrace = 0` for zero-overhead MCU mode), step quotas (`FE002`), and non-tail call depth guards (`FE003`).
  * Added memory amplification limits (`rlMaxOutputBytes` and `rlMaxCollectionLen` -> `FE001`) and monotonic local `maxSteps` quotas in `jail` policies (`RE037` / `JE003`).
* **Bitwise Primitives, HTTP Stack & Dynamic Plugins**:
  * Added `hb.bits` bitwise operations, `os/net` TCP networking, `os/http` pure functional web server (`bytesResponse`, `textResponse`, `jsonResponse`, `fileResponse`), `std/hash` (SHA-256), and `hb.plugin` dynamic loading.
* **CLI Tooling & Package Dependency Auditing**:
  * Added `init` and `check` CLI commands, flat package dependency resolution, capability profiles (`--caps`), and transitive permission auditing.

### 🐛 Bug Fixes & Refactoring

* Fixed `Taskfile.hb` self-hosted execution issues, improved `os/task` internal scheduling, and updated REPL documentation for `os/task` and new stdlib modules.
* Standardized structured `HostKindError` categories (`NotFound`, `PermissionDenied`, `InvalidSocket`, `EndOfFile`, etc.) across all `os/*` modules.
* Decoupled evaluator internals into orthogonal `Config`, `Env`, and `State` layers and hardened the black-box FFI boundary.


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
