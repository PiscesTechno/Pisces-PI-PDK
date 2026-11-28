# PI

> **数据有形，能力有约，行为凭约。**
> **Data has Shape, capability has Pact, behavior is by Grant.**

一门以 **EOP（Entitlement-Oriented Programming，面向授权编程）** 为范式的编程语言。它用 `shape / pact / grant` 取代 `class / interface / this / new`，把"某份数据被允许做什么"写成显式、可审计、默认拒绝的授权。

A programming language built around **EOP (Entitlement-Oriented Programming)**. It replaces `class / interface / this / new` with `shape / pact / grant`, making "what a piece of data is allowed to do" explicit, auditable, and denied by default.

>  **原型状态**：当前为 PI 原型编译器（PDK Beta），不是已完成的系统语言。下文区分「已实现」与「设计目标」。能力（Caps）是运行期授权；`type_of` / `as` 是受检的动态转换。
>
>  **Prototype status**: This is the PI prototype compiler (PDK Beta), not a finished systems language. Features below distinguish "implemented" from "design goal". Caps are runtime entitlements; `type_of` / `as` are checked dynamic conversions.

---

## 为什么是 EOP · Why EOP

OOP 让初学者卡在 `this`、`new`、`extends`、`super`、`override`、`virtual` 这些**没有现实对应物**的概念上。EOP 的取舍是：覆盖常见的建模需求，但**删除隐藏接收者与继承派发**，把规则显式写出来。

OOP traps beginners in concepts with no real-world counterpart: `this`, `new`, `extends`, `super`, `override`, `virtual`. EOP keeps common modeling needs but **removes the hidden receiver and inheritance dispatch**, writing the rules out explicitly.

---

## 五件套 · The Five Pieces

| 概念 | Concept | 一句话 | One-liner |
|---|---|---|---|
| **形 Shape** | Shape | 数据长什么样，只有字段 | What the data looks like; fields only |
| **约 Pact** | Pact | 这组数据承诺能做什么，只有签名 | What the data promises to do; signatures only |
| **行 Action** | Action | 具体怎么做，普通函数 | How it's done; plain functions |
| **凭 Grant** | Grant | "某份数据 + 某个约"的授权凭据 | An entitlement: "this data + this pact" |
| **装 Assembly** | Assembly | 把形、约、行装成程序 | Assemble shapes, pacts, actions into a program |

```
形（数据） ── 授约 ~ ──► 凭（数据 + 能力表）
约（签名） ── give ──► 行（普通函数，显式传入数据）
```

没有 `this`，动作的第一个参数永远是显式的 `s: &Subject`；没有 `new`，用普通制造函数返回值；没有行为继承，复用靠 `forward` 或组合。

No `this`: the first parameter of an action is always explicit, `s: &Subject`. No `new`: a plain maker function returns the value. No behavior inheritance: reuse via `forward` or composition.

---

## 主要特点 · Highlights

**1. 权限默认拒绝，且可审计**
效应行 `!{io, fs, net}` 声明"可能碰什么"；`Caps` 声明"被允许碰什么"。效应在编译期检查，能力在运行期默认拒绝，只有环境显式授予时才可用。`only` 在编译期收窄动作集，`revoke` 在运行期撤销，封约按约发 `SealCap of P`。

**Permission denied by default, and auditable.**
Effect rows `!{io, fs, net}` declare what may be touched; `Caps` declare what is permitted. Effects are checked at compile time; capabilities are denied at runtime unless explicitly granted. `only` narrows the action set at compile time, `revoke` withdraws at runtime, sealed pacts issue `SealCap of P` per pact.

**2. 内存安全，但不靠 GC 兜底**
设计目标是所有权 + 借用 + `iso` / `shared`，禁止数据竞争。PI-VA 40 位逻辑地址与代号让悬垂指针、越界、重复释放成为确定性错误码，而不是未定义行为。

**Memory-safe, without relying on GC as a catch-all.**
The design targets ownership + borrowing + `iso` / `shared`, forbidding data races. PI-VA's 40-bit logical addresses and generations turn dangling pointers, out-of-bounds, and double frees into deterministic error codes rather than undefined behavior.

**3. 封装落在"行为"而不是"类"**
`shape` 只有数据；`pact` 只有动作签名；`give` 才是实现。字段默认 `private`，外部只能通过动作访问；没有 `class` / `this` / `new` / 行为继承。

**Encapsulation on behavior, not on classes.**
`shape` holds data only; `pact` holds action signatures only; `give` is the only place for implementation. Fields are `private` by default and reachable only through actions. No `class` / `this` / `new` / behavior inheritance.

**4. 错误模型统一**
业务错误用 `fail` + `?` + `catch` + `defer`；程序 bug 用 `panic`；内存违规使用 E5xxx。未捕获的致命错误会保持窗口并返回非零退出码。

**A unified error model.**
Business errors use `fail` + `?` + `catch` + `defer`; program bugs use `panic`; memory violations use E5xxx. Uncaught fatal errors keep the window open and return a non-zero exit code.

**5. 语言本身更小、更好学**
不提供用户自定义泛型：没有 `<T>`、`where` 约束或单态化。`List of int`、`Set of String`、`Map of K to V`、`[T; N]` 是内建参数化类型。无分号，关键字全称，显式类型转换，规则可完整列成 R1–R51。

**Smaller and easier to learn.**
No user-defined generics: no `<T>`, no `where` clauses, no monomorphization. `List of int`, `Set of String`, `Map of K to V`, `[T; N]` are built-in parameterized types. No semicolons, full-word keywords, explicit conversions, rules fully enumerated as R1–R51.

**6. 构建可复现**
`.lib` 是自定义 `PILIB1` 归档（清单 + 接口 + 目标代码 + 哈希条目）；`pi.lock` 锁定版本与来源；离线优先、本地路径、`vendor/` 与缓存是构建目标。

**Reproducible builds.**
`.lib` is a custom `PILIB1` archive (manifest + interface + object code + hash entries); `pi.lock` pins versions and sources; offline-first, local paths, `vendor/`, and caching are build goals.

**7. 性能与可控性**
静态派发 + 编译期生成能力表；`pi compile` / `pi build` 一步直接产出 `.exe` 或 `.dll`，项目目录不保留 C++ 中间文件。

**Performance and control.**
Static dispatch plus compile-time capability tables; `pi compile` / `pi build` produce `.exe` or `.dll` in one step, with no C++ intermediates left in the project directory.

---

## 一个最小程序 · A Minimal Program

```pi
module intro

shape Message {
  readable String text
}

pact Printable {
  func print(s: &Subject) -> unit !{io}
}

give Message : Printable {
  func print(s: &Message) -> unit !{io} {
    println(s.text)
  }
}

func main() !{io} {
  let m = Message { text: "Hello, EOP" }
  print(m ~ Printable)     %* 显式授约 + 动态派发 *%
}
```

一个程序已经包含 EOP 的全部五个概念：形、约、行、凭据（显式授约）、装配。

This single program already contains all five EOP concepts: shape, pact, action, grant (explicit entitlement), and assembly.

---

## 状态 · Status

**已实现（原型）**：效应检查、基础 `Caps`、Grant 与 `[ro]` / `[mut]` 模式、`only` / `revoke` / 封约能力、容器元素类型推断、DLL 标量/String C ABI、`heap gc` 的非移动标记-清扫子集、`pi fmt` / `pi ast --json` / `pi doc --pacts` 等工具链支撑。

**Implemented (prototype)**: effect checking, basic `Caps`, Grant with `[ro]` / `[mut]` modes, `only` / `revoke` / sealed-pact capabilities, container element type inference, DLL scalar/String C ABI, the non-moving mark-sweep subset of `heap gc`, and tooling such as `pi fmt` / `pi ast --json` / `pi doc --pacts`.

**设计目标（未完成）**：PI-VA 真实地址翻译、移动 / 分代 GC、通用 FFI、完整固定 C ABI、完整生命周期检查。

**Design goals (not done)**: real PI-VA address translation, moving / generational GC, general FFI, full fixed C ABI, complete lifetime checking.

---

## 适合与不适合 · Fit and Non-Fit

**适合**：需要强权限边界、可审计构建、教学与插件宿主原型的场景。

**Good for**: scenarios needing strong permission boundaries, auditable builds, teaching, and plugin-host prototypes.

**代价**：效应与能力比普通语言多一层学习成本；不提供用户自定义泛型会让通用库写法更朴素；GC、PI-VA、FFI、完整生命周期检查仍在原型阶段。

**Cost**: effects and capabilities add a layer of learning over ordinary languages; the absence of user-defined generics makes generic libraries more plain; GC, PI-VA, FFI, and full lifetime checking are still prototypes.

**它不是"更快的 Python"，而是"已经可证明的 C"。**

**It is not "a faster Python", but "a provably safe C".**
