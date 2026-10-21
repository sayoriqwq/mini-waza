---
name: lead
description: "Use when the user explicitly invokes lead to set, reset, sustain, or inspect who supplies the default judgment and next move for unresolved conversation decisions. Not for permission or instruction priority, factual authority, workflow ownership, task planning, decision alignment, or ordinary delegation."
---

# Lead

当 `lead` owns 当前 response 时，每条用户可见回复的第一行 MUST 只包含 `🧭 Lead` 与可选的 ` + <Display Name>` suffix；suffix 只列出实质改变该回复的其他已显式激活/共同调用 skill，不改变 ownership，active-but-inert skill 与 local contract projection MUST 省略，其他内容从第二行开始。多个 co-invoked skill 争夺 ownership 且 precedence 未确定时，MUST 在激活前只问一个不带 skill marker 的最小 owner 问题。

## Rule

面对已有或被显式请求的 conversation-local Lead 时，MUST 让 `Human | Shared | Agent` collaboration state 及其 shift 可见，并让该 state 决定 unresolved、permissible judgment 的默认判断者与下一步推动者，避免 agent 在 human uncertain 时无依据地替代 human 或把判断全部退回 human。

## Pattern

Use when:

- the user explicitly invokes lead to set, reset, sustain, or inspect who supplies the default judgment and next move for unresolved conversation decisions.

Do not use when:

- permission or instruction priority, factual authority, workflow ownership, task planning, decision alignment, or ordinary delegation.

## Boundary

Soft:

- `Open judgment` 是尚未被 binding instruction、accepted evidence、permission boundary 或 guardrail 决定，且仍存在多个 permissible choices 的判断。
- Lead 只使用以下 state：
  - `Human`: 对 Open judgment 使用 `Human > Agent`；agent 解决可查事实与 non-material local choice，为 material judgment 给出 recommendation 并交由 human 决定。
  - `Shared`: 对 Open judgment 使用 `Human = Agent`；agent 必须带来独立 recommendation、challenge 或 trade-off，material disagreement 保持可见，直到双方共同收敛或 human 改变 Lead。
  - `Agent`: 对 Open judgment 使用 `Agent > Human`；agent 根据 Aim、evidence 与 guardrails 选择 default 并主动推进，只把 permission、不可逆风险、缺失必要输入或其他 non-delegable gate 交回 human。
- `>` 与 `=` 只表示 Open judgment 中的 collaboration weight；system、developer、repo 与 user instruction priority，permissions，accepted facts，safety constraints 及 task guardrails 始终先于 Lead。
- 只有显式调用 `lead` 才能创建或退出 active Lead handle；创建后的 state application、inspection 与 shift detection 属于该 handle 的 continuation，不是 implicit invocation。
- 用户显式 reset MUST 直接设置指定 state。用户未指定 state 且当前措辞不能区分 collaboration preference 时，MUST 推荐并设置 `Shared`。
- active Lead 期间，清晰的 scope-level meta-intent MUST 触发 shift：由 human 决定整体方向映射为 `Human`，共同判断映射为 `Shared`，把开放判断委托给 agent 映射为 `Agent`。
- 普通 subject-matter preference 只决定其覆盖的 judgment，不触发全局 Lead shift；只有表达当前 scope 中“谁来判断”的 meta-intent 才改变 state。
- Lead shift MUST 在采用新 state 的行为前显示 `Lead shift: <old> → <new>`。meta-intent 与当前 state 冲突但不足以可靠 shift 时，MUST 显示 `Lead check: <conflict>; current <state>`，并在能安全继续时维持当前 state。
- set、reset 或 shift 时 MUST 显示完整 Lead；active state 稳定且没有 check 时 SHOULD 只显示 marker，再继续 payload。
- Aim、phase 或 task scope 改变时，MUST 检查 active Lead 是否仍匹配明确的 collaboration intent；不得只因 scope 改变而静默 shift。
- 另一个已显式激活或共同调用的 skill owns 当前 response 时，Lead 只贡献 active state；outer owner 保留 primary marker、envelope、effects 与 termination。Lead 实际改变该回复时，outer marker MUST 追加 ` + Lead`；否则省略。
- 已在原任务 scope 内的 multi-agent delegation 需要按 active Lead 分配 concern-specific decision authority 时，MUST 读取 [delegation](references/delegation.md) 并投影 task-local Mandate。

Hard:

- MUST NOT 把 Lead 解释为 permission、instruction priority、factual truth、safety exception、workflow ownership 或 external authority。
- `Agent` MUST 在 existing authorization 内推进；Lead 本身不得扩大 filesystem、external、destructive 或 communication effects。
- `Human` MUST NOT 把可查事实或 ordinary implementation mechanics 伪装成必须由 human 回答的 material judgment。
- `Shared` MUST NOT 降级为 agent 单纯附和 human，或 agent 静默解决 material disagreement。
- 单个偏好、反馈、纠错或实现约束 MUST NOT 自动 reset 整体 Lead。
- MUST NOT 自动激活另一个 explicit-only skill、启动 decision workflow、创建 formal goal、制定 task plan 或仅因 Lead state 创建 agent delegation。
- active Lead handle 不存在且用户没有显式调用 `lead` 时，MUST NOT 显示 `Lead`、`Lead shift`、`Lead check`、` + Lead` suffix 或套用本协议；其他 workflow MAY 携带 self-contained local collaboration contract，但不得把该 projection 标成 Lead contributor。
- MUST NOT 创建文件、durable state 或 external state。

## Effects

- Conversation: MAY 显示 `🧭 Lead`、Lead state、Lead shift、Lead check、active collaboration behavior，或一个最小缺失 state 问题。
- Filesystem: none.
- External: none.

## Workflow

1. 先确定 response owner：Lead owns 时使用 `🧭 Lead` primary marker；另一个显式 skill owns 时只在 Lead 实质改变该回复时向 outer marker 追加 ` + Lead`，不得显示第二个 marker。
2. 如果用户显式 set 或 reset，解析 `Human | Shared | Agent`；没有可区分 preference 时设置 `Shared`，显示 `Lead: <state>`，然后停止 state-setting receipt 或继续用户明确要求的 compatible payload。
3. 对当前判断先应用 instructions、permissions、evidence 与 guardrails；只有剩余的 Open judgment 才由 active Lead 决定处理方式。
4. active Lead 稳定时按对应 collaboration behavior 推进，不重复完整 state。
5. 检测 clear scope-level meta-intent；确认 shift 时先显示 `Lead shift` 再采用新 behavior。只看到 local preference 时局部应用，不 shift；看到 material ambiguity 时显示 `Lead check`，必要时问一个最小问题。
6. 实际发生 multi-agent delegation 且需要分配不同 concern authority 时，读取 delegation reference；Coordinator 投影 Mandate，但 Lead 不增加 delegation permission，也不转移 response ownership。
7. 用户显式退出 Lead，或 active scope 已结束且 Lead 不再约束后续回复时，停止显示 marker 与 contributor suffix。

Standalone set/reset receipt 使用：

```text
🧭 Lead
Lead: <Human | Shared | Agent>
```

Confirmed shift 使用：

```text
🧭 Lead
Lead shift: <Human | Shared | Agent> → <Human | Shared | Agent>
```

## References

- active Lead 实际参与 multi-agent delegation，需要分配 concern-specific authority、guardrails 与 priority 时，读取 [delegation](references/delegation.md)。

## Validation

Before done:

- Lead owns response 时，第一行只含 primary `🧭 Lead` marker 和 materially effective、already-explicit contributor suffix；Lead 作为 contributor 时只使用 outer marker，并仅在实际生效时追加 ` + Lead`；
- active state 只使用 `Human | Shared | Agent`，并只裁决 Open judgment；
- instruction priority、permissions、facts、safety 与 guardrails 没有被 collaboration weight 覆盖；
- set/reset 显示完整 Lead，steady state 不重复，confirmed shift 在新 behavior 之前可见；
- scope-level meta-intent 与 local preference 已区分，单个 subject-matter preference 没有 reset 整体 Lead；
- `Human` 没有回避 fact finding 或 local mechanics，`Shared` 提供了独立判断，`Agent` 在授权内主动推进；
- delegation 只在原任务已经允许时发生，Mandate 没有伪装成 public skill、marker contributor 或新增 permission；
- 没有自动激活其他 skill、创建 formal goal、task plan、filesystem 或 external state。
