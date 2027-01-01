# Huaben (花本) & Tihua (提花)

English | [简体中文](./README_zh-CN.md)

> **"Huaben" defines the pattern; "Tihua" weaves the text.**  
> *“花本”定其纹，“提花”织其文。*

**Huaben (花本)** is a deterministic-by-default functional microkernel programming language designed for automation scripting, secure sandboxing, code generation, and embedded control. It natively provides nominal algebraic data types (`data`) with deterministic pattern matching (`match ... end`), generative nominal sealing (`brand`), a single unshadowable kernel root of trust (`hb`), deterministic resource scopes (`ResScope`), and orthogonal string/byte literals.  
**Tihua (提花)** is the official command-line runtime (CLI) and interactive REPL built on top of Huaben, bundled with a desktop scripting standard library and a fine-grained capability sandbox.

> 🚧 **Project Status: Alpha Prototype (Core Grammar & Type System Finalized)**  
> The current interpreter and standard library are implemented in Haskell to validate language semantics, ahead of a planned evolution to a Bytecode VM and a pure Rust `#![no_std]` microkernel port (capable of targeting resource-constrained embedded devices).  
> Download the prebuilt `tihua` binary from the **[Releases](../../releases)** page to try it out, and feel free to open an **Issue** for bug reports, edge cases, or language design feedback!

---

## 🌸 Naming Philosophy: From Drawloom to Microkernel

The ancient Chinese **Drawloom (提花机)** is regarded as one of the world's earliest programmable devices. Its operation relies on two core components:

1. **Huaben (花本 / Pattern Book)**: The punched pattern cards—a **declarative** blueprint. It does not produce fabric directly; it defines the exact rules for how warp and weft threads interlace.
2. **Tihua (提花 / Figured Weaving)**: The execution process. By lifting specific warp threads to let data (weft) pass through, it weaves static patterns into rich, dynamic textiles.

This aligns naturally with the layered architecture of the project:

* **`huaben` (Language Spec & Microkernel)**: A pure, strip-down evaluation kernel built on a minimal orthogonal set of primitives.
* **`stdlib` (Standard Library)**: Pure functional modules (`std/*`) and OS capability modules (`os/*`) bootstrapped on top of kernel primitives.
* **`tihua` (Official CLI & REPL)**: The daily productivity runtime for desktop scripting, featuring capability sandboxing and built-in documentation introspection.

---

## ✨ Key Features

* **🔒 Deterministic-by-Default & Single Root of Trust (`hb`)**: Strict evaluation by default for predictable execution order. All pure built-in primitives live under the unshadowable reserved keyword `hb` (e.g., `hb.list.fold`, `hb.dict.get`, `hb.bytes.slice`), guaranteeing zero spoofing or shadowing in any scope.
* **🧩 Nominal Algebraic Data Types (`data`) & Backtrack-Free Pattern Matching (`match ... end`)**: Declare nominal sum types with static exhaustiveness checking, nested container destructuring, deterministic string prefix/suffix matching (`'Bearer ' <> tok`, `base <> '.hb'`), and binary slice matching (`%[ 0x89, 'PNG', ..rest ]`).
* **🛡️ Generative Nominal Sealing (`brand`)**: Without heavy OOP class hierarchies, separate `(mark, seal, unseal)` capabilities and `mark::literal` syntax isolate trusted source literals from untrusted runtime input, supporting consumer-side `eq`, `hash`, and `show` hooks to prevent injection and type confusion at the kernel level.
* **📐 Zero-Semicolon, Zero-Backslash & Orthogonal Literals**: No semicolons `;` and no backslash `\` escaping anywhere in the language; `--` denotes comments and `::` is dedicated to seal qualification. A symmetric percent matrix unifies extended structures: `'...'` / `%'...'%` (raw UTF-8 text), `"..."` / `%"..."%` (template strings), `%{...}` (dynamic maps), and `%[...]` (immutable raw `Bytes` mixing `0x`/`0b` integers and static raw strings).
* **🧵 First-Class Template Strings & Control Flow**: All double-quoted/percent template strings natively support `${...}` interpolation and line-leading `@let`, `@if`, `@elif`, `@else`, and `@for` directives, pairing with `brand` for lazy dual-channel safe rendering.
* **📦 Fine-Grained Capability Sandbox (`--sandbox` / `--caps`)**: Run untrusted codegen scripts in a strict pure sandbox (stripping all filesystem, network, and process side effects), or tailor module permissions via `--allow` and `--deny`.
* **⚖️ Explicit Region State & Deterministic Resource Scopes**: Zero global state and immutability by default; when local or cross-coroutine mutable state is needed, explicit `hb.region` scopes allocate lifecycle- and ownership-guarded `Cell` and `Atom` slots, while external handles (such as `os/net` sockets) bind deterministically to `ResScope` (`hb.res.with`) as unforgeable sealed values.

---

## 🚀 Quick Start

### 1. Download `tihua`

1. Go to the **[Releases](../../releases)** page and download the prebuilt archive for your platform (`x86_64-linux`, `aarch64-linux`, or `x86_64-windows`).
2. Extract the archive and place `tihua` (or `tihua.exe`) in your system `PATH`.

### 2. Interactive REPL & Built-in Introspection

Run `tihua` without arguments to enter the interactive REPL. Use `:m` and `:i` to inspect available modules, type signatures, and summaries right inside the terminal:

```text
$ tihua
hb> :h
REPL Commands:
  :help, :h          Show this help message
  :modules, :m       List all available modules in current sandbox/bundle
  :info <expr>, :i   Inspect module exports or callable arity
  :defs              Show accumulated imports and definitions
  :reset             Clear current session state
  :quit, :q          Exit REPL
  <line>\            Continue input on next line

hb> :i hb.list
Module 'hb.list':
  Summary: Core strict list primitives and O(N) traversal combinators.
  Exports:
    - concat :: [a] -> [a] -> [a]
    - cons :: a -> [a] -> [a]
    ...

hb> :i hb.list.cons
Callable: hb.list.cons (arity: 2, remaining: 2)
  Signature: a -> [a] -> [a]
  Summary:   Prepend a single element to the front of a list.
```

### 3. Run Your First Huaben Script

Create `hello.hb` (executable scripts enter at `def main`):

```haskell
-- hello.hb
def greet = \target items -> %"
Hello ${target}!
@if (hb.list.len items > 0)
Today's tasks:
@for (item in items)
  - [ ] ${item}
@end
@else
All clear!
@end
"%

def main = greet "Huaben" ["Write code", "Run tests", "Drink tea"]
```

Run the script with `tihua`:

```bash
# Execute script directly
tihua hello.hb

# Pass CLI arguments to the script (read via import 'os/env')
tihua script.hb -- arg1 arg2

# Execute in strict pure sandbox (strips all I/O, process, and env side effects)
tihua --sandbox hello.hb

# Fine-grained permissions (e.g., allow pure + timer, deny filesystem access)
tihua --caps pure,timer --deny os.fs script.hb
```

---

## 📖 5-Minute Quick Tour

### 1. Bindings, Collections, Functions & Pipelines

```haskell
-- Top-level bindings (no semicolons; optional trailing commas in collections)
def nums  = [1, 2, 3, 4, 5]                     -- List
def user  = { name = "Alice", age = 30 }        -- Record (static fields)
def pair  = ("acme", 1001)                      -- Tuple (at least 2 elements)
def meta  = %{ "env" => "prod", "ver" => 1 }    -- Dict (dynamic hash map)
def magic = %[ 0x89, 'PNG', 0x0D, 0x0A ]        -- Bytes (immutable raw byte sequence)

-- Curried functions, nested destructuring & pipeline |>
def add = \a b -> a + b
def describe = \{ name, age } -> "${name} (${age})"

def total =
  nums
    |> hb.list.filter (\x -> x > 2)
    |> hb.list.fold add 0
```

### 2. Orthogonal String Matrix (Zero Backslash Escaping)

Backslashes `\` are always treated as literal characters. Single quotes denote **Raw Strings** and double quotes denote **Template Strings**; both span multiple lines directly and widen with symmetric `%` counts to avoid delimiter collisions:

```haskell
-- 1. Raw Strings: zero escaping, zero interpolation
def win_path = 'C:\Windows\System32\drivers\etc\hosts'
def with_quote = %'It's a raw string with a single quote'%
def widened_raw = %%'Contains '% delimiter safely'%%

-- 2. Template Strings: supports ${...} interpolation ($${ to escape) and @ directives (@@ to escape)
def greeting = "Hello ${user.name}, backslash \ stays literal!"
def doc = %"
She said "Hi ${user.name}!"
@for (n in hb.list.range 1 4)
  * Item #${n}
@end
"%
```

### 3. Algebraic Data Types (`data`) & Pattern Matching (`match ... end`)

```haskell
data Packet = Auth _ | RawBytes _ | Invalid

def parse = \input ->
  match input
    | 'Bearer ' <> token if token != '' -> Auth token
    | %[ 0x01, cmd, ..payload ]         -> RawBytes (cmd, payload)
    | _                                 -> Invalid
  end
```

### 4. Nominal Sealing (`brand`): Preventing SQL Injection

Mint unforgeable nominal types with `brand`, construct sealed literals via `mark::literal`, and parameterize dynamic inputs automatically using the dual-channel left-fold template renderer:

```haskell
-- Destructure (mark, seal, unseal); ignore runtime 'seal' with _ so only literals can mint Sql
def (sql, _, unseal_sql) = brand { name = "Sql" }

def query_user = \user_input ->
  sql::%"SELECT * FROM users WHERE name = ${user_input}"%

def render_sql = \q ->
  (unseal_sql q) {
    init = { query = "", params = [] },
    onText = \acc txt -> { query = "${acc.query}${txt}", params = acc.params },
    onInterp = \acc val -> { query = "${acc.query}?", params = acc.params ++ [val] }
  }

def main =
  let evil = "admin' OR '1'='1",
      res = render_sql (query_user evil)
  in %"SQL: \({res.query} \vert{} Params:\){hb.str res.params}"%
  -- Output => SQL: SELECT * FROM users WHERE name = ? | Params: [%'admin' OR '1'='1'%]
```

### 5. Static Module Imports

```haskell
import 'std/string' as str
import 'os/env' as env

def main =
  let host = env.getOr '127.0.0.1' 'APP_HOST',
      parts = str.split '.' host
  in hb.str parts
```

---

## 💬 Feedback & Discussion

The project is currently in active iteration to validate language ergonomics before the port. Your real-world feedback is invaluable:

* **Found a parser error, runtime bug, or `--sandbox` bypass?** Please open an **Issue** with a minimal `.hb` reproduction (sandbox bypasses are treated as high-priority bugs).
* **Something feels awkward or ambiguous in the syntax?** Feel free to start a discussion while core grammar details are still malleable.
* **Missing standard library helpers for daily scripting?** Let us know your use cases!
