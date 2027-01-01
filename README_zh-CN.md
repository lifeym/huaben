# 花本 (Huaben) & 提花 (Tihua)

[English](./README.md) | 简体中文

> **“花本”定其纹，“提花”织其文。**  
> *Patterns defined, textiles rendered.*

**Huaben（花本）** 是一门默认确定性（Deterministic-by-Default）的函数式微内核编程语言，专为自动化脚本、安全沙箱、代码生成及嵌入式控制而设计。它原生提供名义代数数据类型（`data`）与确定性模式匹配（`match ... end`）、生成式名义印章（`brand`）、单一不可遮蔽内核信任根（`hb`）、确定性资源作用域（`ResScope`）以及正交字符串/字节流字面量。  
**Tihua（提花）** 是基于 Huaben 构建的官方命令行运行时（CLI）与交互式 REPL，内置桌面脚本标准库与细粒度能力沙箱，开箱即用。

> 🚧 **项目状态：Alpha 原型验证期（核心文法与类型体系已定型）**  
> 当前解释器与标准库基于 Haskell 完成验证，下一步将演进至字节码虚拟机与纯 Rust `#![no_std]` 微内核移植（支持裁剪至资源受限的嵌入式设备）。  
> 欢迎前往 **[Releases](../../releases)** 页面下载对应平台的 `tihua` 可执行文件直接体验，随时在 **Issues** 中反馈 Bug、边缘用例或讨论语法设计！

---

## 🌸 命名哲学：从提花机到微内核语言

中国古代的**提花机**（Drawloom）被认为是世界上最早的可编程设备，其运作核心由两部分组成：

1. **花本 (Huaben)**：穿孔的纹板，是**声明式**的逻辑蓝图。它不直接产出布料，只定义“经线”与“纬线”交织的精确规则。
2. **提花 (Tihua)**：织造的执行过程。让数据穿过纹板，将静态的“花本”转化为千变万化的织物。

这与本项目的分层架构高度契合：

* **`huaben`（语言规范与微内核）**：纯粹、可裁剪的求值内核，保持极简正交的原语集。
* **`stdlib`（标准库）**：基于内核原语自举的纯函数模块（`std/*`）与系统能力模块（`os/*`）。
* **`tihua`（官方 CLI & REPL）**：面向桌面日常开发与脚本自动化的命令行运行时，支持能力沙箱隔离与自省文档查询。

---

## ✨ 核心特性

* **🔒 默认确定性与单一信任根 (`hb`)**：默认采用严格求值（所见即所得的执行时序）；所有内置纯内核原语收拢在不可遮蔽保留字 `hb` 下（如 `hb.list.fold`、`hb.dict.get`、`hb.bytes.slice`），任何作用域均无法篡改或掉包，代码审计一目了然。
* **🧩 名义代数数据类型（`data`）与零回溯模式匹配（`match ... end`）**：支持携带静态穷尽性检查的 `data` 变体声明，支持嵌套容器解构、确定性字符串前后缀匹配（`'Bearer ' <> tok`、`base <> '.hb'`）以及二进制切片匹配（`%[ 0x89, 'PNG', ..rest ]`）。
* **🛡️ 生成式名义印章 (`brand`)**：无需繁重的 OOP 类体系，通过三权分立的 `(mark, seal, unseal)` 能力与 `mark::literal` 字面量隔离可信输入与外部动态数据，支持消费期 `eq`、`hash`、`show` 协议钩子，从语言层杜绝注入与类型混淆。
* **📐 零分号、零反斜杠与正交数据字面量**：全语言废除分号 `;` 与反斜杠 `\` 转义，以 `--` 作为注释，`::` 专用于印章限定；对称百分号矩阵统一扩展结构：`'...'` / `%'...'%`（纯原始 UTF-8 文本）、`"..."` / `%"..."%`（模板字符串）、`%{...}`（动态字典）以及 `%[...]`（不可变原始字节流 `Bytes`，支持 `0x`/`0b` 与静态字符混编）。
* **🧵 一等模板字符串与控制流**：所有双引号/百分号模板字符串均原生支持 `${...}` 插值与行首 `@let`、`@if`、`@elif`、`@else`、`@for` 控制流，并与印章系统结合支持惰性双通道安全渲染。
* **📦 细粒度能力沙箱 (`--sandbox` / `--caps`)**：支持在纯确定性沙箱模式下执行不可信的 CodeGen 脚本（剥离所有文件、网络与进程副作用），或通过 `--allow` / `--deny` 精确裁剪外部模块权限。
* **⚖️ 显式区域隔离与确定性资源管理**：默认零全局状态、不可变优先；需要局部或跨协程可变状态时，通过显式 `hb.region` 分配受生命周期与所有权保护的 `Cell` 与 `Atom`；外部句柄（如 `os/net` 套接字）统一绑定确定性 `ResScope`（`hb.res.with`）并封装为不可伪造印章，彻底杜绝泄漏与伪造越权。

---

## 🚀 快速开始

### 1. 获取 `tihua` 运行时

1. 前往 **[Releases](../../releases)** 页面，下载对应你操作系统的预编译包（支持 `x86_64-linux`、`aarch64-linux` 与 `x86_64-windows`）。
2. 解压后将 `tihua`（或 `tihua.exe`）放入系统 `PATH` 路径即可使用。

### 2. 交互式 REPL 与内置文档自省

直接运行 `tihua` 即可进入交互式 REPL。推荐直接在 REPL 中使用 `:m` 和 `:i` 随时查看所有可用模块、函数签名与简短说明：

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

### 3. 运行你的第一个花本脚本

新建 `hello.hb`（可执行脚本的入口固定为 `def main`）：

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

执行脚本（支持纯沙箱与细粒度权限控制）：

```bash
# 直接执行脚本
tihua hello.hb

# 向脚本传递命令行参数（通过 import 'os/env' 读取）
tihua script.hb -- arg1 arg2

# 严格纯沙箱模式执行（剥离所有 I/O、进程、环境等副作用，适合安全代码生成）
tihua --sandbox hello.hb

# 细粒度权限控制（例如允许纯计算与定时，但禁止文件系统访问）
tihua --caps pure,timer --deny os.fs script.hb
```

---

## 📖 5 分钟语法速查（Quick Tour）

### 1. 绑定、集合、函数与管道

```haskell
-- 模块顶层绑定（无分号，集合支持可选尾随逗号）
def nums  = [1, 2, 3, 4, 5]                     -- List 列表
def user  = { name = "Alice", age = 30 }        -- Record 静态记录
def pair  = ("acme", 1001)                      -- Tuple 元组（至少 2 个元素）
def meta  = %{ "env" => "prod", "ver" => 1 }    -- Dict 动态哈希映射
def magic = %[ 0x89, 'PNG', 0x0D, 0x0A ]        -- Bytes 不可变原始字节流

-- 柯里化函数、嵌套解构与管道操作符 |>
def add = \a b -> a + b
def describe = \{ name, age } -> "${name} (${age})"

def total =
  nums
    |> hb.list.filter (\x -> x > 2)
    |> hb.list.fold add 0
```

### 2. 正交字符串矩阵（零反斜杠转义）

全语言任何字符串中 `\` 均按字面量保留，不触发转义；单引号为**纯原始字符串**，双引号为**模板字符串**，均支持跨行书写，并通过两端对称的 `%` 数量解决内部引号冲突：

```haskell
-- 1. 原始字符串（Raw String）：零转义、零插值
def win_path = 'C:\Windows\System32\drivers\etc\hosts'
def with_quote = %'It's a raw string with single quote'%
def widened_raw = %%'Contains '% delimiter safely'%%

-- 2. 模板字符串（Template String）：支持 ${...} 插值（$${ 逃逸）与行首 @ 指令（@@ 逃逸）
def greeting = "Hello ${user.name}, backslash \ stays literal!"
def doc = %"
She said "Hi ${user.name}!"
@for (n in hb.list.range 1 4)
  * Item #${n}
@end
"%
```

### 3. 代数数据类型（`data`）与确定性模式匹配（`match ... end`）

```haskell
data Packet = Auth _ | RawBytes _ | Invalid

def parse = \input ->
  match input
    | 'Bearer ' <> token if token != '' -> Auth token
    | %[ 0x01, cmd, ..payload ]         -> RawBytes (cmd, payload)
    | _                                 -> Invalid
  end
```

### 4. 印章系统 (`brand`)：防 SQL 注入实战

通过 `brand` 铸造不可伪造的生成式名义类型，使用 `mark::literal` 构造印章字面量，并利用惰性模板的双通道左折叠渲染器自动参数化外部输入：

```haskell
-- 声明品牌，解构三权分立能力：(字面量印章, 运行时铸造器, 解封器)
-- 此处用 _ 忽略运行时铸造权，确保只有源码中的字面量才能构造 Sql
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
  in %"SQL: ${res.query} | Params: ${hb.str res.params}"%
  -- 输出 => SQL: SELECT * FROM users WHERE name = ? | Params: [%'admin' OR '1'='1'%]
```

### 5. 模块导入（静态声明）

```haskell
import 'std/string' as str
import 'os/env' as env

def main =
  let host = env.getOr '127.0.0.1' 'APP_HOST',
      parts = str.split '.' host
  in hb.str parts
```

---

## 💬 反馈与交流

目前项目正处于高频迭代与语言设计验证阶段，你的真实使用体验对后续的正式版架构至关重要：

* **发现解析报错、求值异常或 `--sandbox` 越权漏洞？** 请在 **Issues** 中附上复现脚本（沙箱越权属于高优先级 Bug）。
* **觉得某处语法不够顺手或有歧义？** 欢迎直接发起讨论。
* **希望在日常脚本中使用哪些 `std/*` 或 `os/*` 能力？** 欢迎告诉我们你的实际场景！
