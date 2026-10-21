---
name: effect
description: "Use when the user explicitly invokes effect to declare, attach, sustain, or inspect the expected mutation surface of one execution. Not for post-task audits, permission grants, cleanup or rollback, static skill capability documentation, or ordinary execution without an Effect declaration."
---

# Effect

当 `effect` owns 当前 response 时，每条用户可见回复的第一行 MUST 只包含 `🧭 Effect` 与可选的 ` + <Display Name>` suffix；suffix 只列出实质改变该回复的其他已显式激活/共同调用 skill，不改变 ownership，active-but-inert skill 与 local contract projection MUST 省略，其他内容从第二行开始。与 executing skill 共同调用时，executing skill MUST own response，Effect 只作为 contributor；多个 co-invoked skill 争夺 execution ownership 且 precedence 未确定时，MUST 在激活前只问一个不带 skill marker 的最小 owner 问题。

## Rule

面对一个显式 Effect Declaration 时，MUST 在第一次 mutation 前让该 execution 的 expected `Project Output | Host Side Effect | External Effect` 可见，并在 prospective undeclared effect 发生前显示 seam，避免执行 skill 把静态 capability、动态意图与现有授权静默混为一体。

## Pattern

Use when:

- the user explicitly invokes effect to declare, attach, sustain, or inspect the expected mutation surface of one execution.

Do not use when:

- post-task audits, permission grants, cleanup or rollback, static skill capability documentation, or ordinary execution without an Effect declaration.

## Boundary

Soft:

- `Static Effects` 是 owning skill 的 `## Effects` 所声明的最大 capability surface；它描述该 skill 可能做什么，不表示本次 invocation 一定会做，也不构成 user authorization。execution 没有 public skill owner 时，MUST 从 current task、repo instructions 与 platform effect boundary 投影 one-shot Static Effects，不得据此激活或伪造另一个 skill。
- `Effect Declaration` 是一个 execution-local、conversation-only contract，只列出本次 invocation 预计产生的 material observable mutations；它 MUST 是 Static Effects 与 existing authorization 的子集。
- 每个 declared item MUST 具有一个 Boundary：
  - `Project Output`: 操作明确要保留、属于当前 project boundary 的 intended deliverable。仅仅位于 project path 内，不自动成为 Project Output。
  - `Host Side Effect`: 操作在本机引起、越过 Project Output 或 Ephemeral Runtime State 边界的 observable state change；包括 project path 内的 undeclared residue。
  - `External Effect`: 对 remote service、account、message、task、repository host 或其他非本机系统的 state mutation。
- `Ephemeral Runtime State` 只在 operation 期间存在并在结束时自动销毁，默认不进入 declaration；cleanup 不保证时，MUST 在 mutation 前按其可能残留的 Boundary 声明。
- Boundary、Expectation 与 Authority MUST 保持正交：
  - `Declared`: mutation 已在当前 Effect Declaration 中。
  - `Undeclared`: prospective mutation 不在当前 declaration 中。
  - `Unexpected`: mutation 已知已经发生，但此前不在 declaration 中。
  - declaration 只表达 expectation；authority 仍来自 system、developer、repo、user request、approval 与 owning workflow contract。
- declaration MUST 在 owning execution 的第一次 material mutation 前显示；read-only execution 显式调用 Effect 时 MUST 使用三个 Boundary 的 `none` declaration，使无 mutation expectation 可见。
- declaration MUST 使用足以判断 boundary 与 authority 的 bounded target/action；MAY 聚合等价文件或同一受控 surface，不得把 plan、完整 file list、raw commands 或 implementation transcript 复制进 declaration。
- 只有显式调用 `effect` 才能创建、更新或退出 active Effect handle；同一 owning execution 内的 declaration application、check 与 known variance disclosure 属于 state continuation，不是 implicit invocation。
- standalone Effect MAY 为紧接着的一个 execution 建立 declaration；与 executing skill 显式共同调用时，executing skill owns marker、envelope、mutation effects、approval、termination 与 final delivery，Effect 只贡献 declaration seam。
- outer owner 实际采用 Effect Declaration 时，其 marker MUST 追加 ` + Effect`；Effect active-but-inert 时省略。Effect 不得显示第二个 marker。
- prospective `Undeclared` item MUST 在 mutation 前显示 `Effect check`：
  - item 同时位于 Static Effects 与 existing authorization 内时，MUST 先可见地 amend declaration，再由 owner 继续；无需只因 Effect 再索取一次 approval。
  - item 超过 Static Effects、existing authorization、destructive boundary 或其他 protected seam 时，MUST 停在 mutation 前，由 owning workflow 取得所需 authority 或改变方案。
- 已知发生的 `Unexpected` item MUST 准确显示 `Unexpected effect`，不得 retroactively 标成 Declared；后续 recovery、cleanup、audit 或 acceptance 仍由 owning workflow 或用户显式调用的专门 workflow 决定。
- owning execution 完成、取消、被替换或 scope 改变后，active Effect handle MUST 结束；不得静默继承到下一个 execution。

Hard:

- MUST NOT 把 declaration 当作 authorization、approval、evidence、audit result、cleanup promise 或 actual-state inventory。
- MUST NOT 只为证明“没有其他 effect”而扫描 host、filesystem、external systems、tool history 或 conversation history。
- MUST NOT 持久化 ledger、生成 audit artifact、创建 cleanup task、执行 rollback，或自动激活 Macwarden 及其他 explicit-only skill。
- MUST NOT 允许 dynamic declaration 扩大 owning skill 的 Static Effects，或允许 contributor Effect 接管 execution ownership、effects 或 termination。
- MUST NOT 在 declaration 显示前执行 material mutation，也不得先产生 effect 再把它补写成 expected。
- active Effect handle 不存在且用户没有显式调用 `effect` 时，MUST NOT 显示 `Effect`、`Effect check`、`Unexpected effect`、` + Effect` suffix 或套用本协议；其他 skill 的普通 `## Effects` 仍保持其静态 contract。
- Effect 自身 MUST NOT 创建 filesystem、host 或 external mutation。

## Effects

- Conversation: MAY 显示 `🧭 Effect`、Effect Declaration、Effect check、Unexpected effect、bounded target/action、authority blocker 或一个最小 scope 问题。
- Filesystem: none；只描述 outer owner 已声明且已授权的 mutation surface。
- External: none；只描述 outer owner 已声明且已授权的 mutation surface。

## Workflow

1. 确认用户显式调用了 `effect`，并确定唯一 execution owner。standalone 时 Effect 只 owns declaration receipt；co-invocation 时 outer owner 使用自己的 primary marker，并在 declaration 实际约束 execution 时追加 ` + Effect`。
2. 读取 current user request、owning skill 的 Static Effects、repo instructions 与已建立 authority；识别一个 bounded execution。多个 materially different scopes 会改变 declaration 时，只问一个最小问题并停在 mutation 前。
3. 将每个 material expected mutation 分类为 Project Output、Host Side Effect 或 External Effect；ordinary Ephemeral Runtime State 省略，cleanup 可能越界时按 residual Boundary 分类。
4. 在第一次 material mutation 前显示完整 declaration；每个 Boundary 都必须出现，没有 item 时写 `none`。
5. owner 按原 workflow 执行。出现 prospective Undeclared item 时，先显示 `Effect check`；若仍在 Static Effects 与 authority 内，显示 amended declaration 后继续，否则停在 seam。
6. 已知有 mutation 先于 declaration 或越过 declaration 时，显示 `Unexpected effect` 与当前已知 target/action；不得声称完成 exhaustive audit，也不得自行 cleanup 或持久化。
7. owner 完成、取消或退出后终止 Effect handle；final response 只在 known variance materially changes the result 时再次显示它，不重复完整 declaration。

Standalone 或 attached declaration payload 使用：

```text
Effect:
- Project Output: <bounded target/action | none>
- Host Side Effect: <bounded target/action | none>
- External Effect: <bounded target/action | none>
```

Prospective drift 使用：

```text
Effect check: undeclared <Project Output | Host Side Effect | External Effect> — <bounded target/action>
```

Known variance 使用：

```text
Unexpected effect: <Project Output | Host Side Effect | External Effect> — <bounded target/action>
```

## References

- 无。

## Validation

Before done:

- Effect standalone 时第一行只含 primary `🧭 Effect` marker 与 materially effective explicit contributors；attached 时 executing owner 保持 primary marker，并且只在 declaration 实际生效时追加 ` + Effect`；
- declaration 在第一次 material mutation 前可见，并完整显示 Project Output、Host Side Effect 与 External Effect 三个 Boundary；
- every declared item 是 Static Effects 与 existing authorization 的子集，declaration 没有被当作 permission；
- Project Output 按 intended ownership 判断而非仅按 path 判断，Ephemeral cleanup 风险已经按 residual Boundary 分类；
- prospective Undeclared effect 在 mutation 前触发 Effect check；authorized subset 先 amend 再继续，越界 item 停在 protected seam；
- known Unexpected effect 没有被 retroactively 标成 Declared，也没有被扩张成 audit、cleanup、rollback 或 persistence workflow；
- declaration 使用 bounded material groups，没有复制 plan、raw commands、完整 file list 或 transcript；
- Effect handle 在 owning execution 结束时终止，没有跨 execution 静默继承；
- Effect 自身没有 filesystem、host 或 external mutation，也没有自动激活其他 skill。
