# Delegation

只在 active Lead 实际参与一个已被原任务和当前环境允许的 multi-agent delegation 时读取。本 reference 定义 task-local projection，不创建另一个 public skill、conversation state 或 marker contributor。

## Roles

- `Coordinator`: response-owning agent；保留 composition、cross-concern arbitration、effects、disclosure、termination 与最终交付责任。
- `Delegate`: 在一个 bounded Scope 内工作；只能使用 Mandate 声明的 concern authority，不能继承 Coordinator 的整体 ownership。
- `Mandate`: Coordinator 为一个 Delegate 投影的 task-local contract。

## Mandate

每个 Delegate 的 Mandate MUST 覆盖：

- `Scope`: Delegate 负责的 bounded deliverable、files 或 question。
- `Guardrails`: 任何方案都必须满足的 non-tradable invariant。
- `Authority`: Delegate 可以决定、建议或 gate 的 concern。
- `Priority`: Guardrails 全部满足后，soft objectives 冲突时的顺序。
- `Escalate`: 必须交回 Coordinator 的 cross-scope conflict、missing authority 或 unresolved gate。

Authority 使用 concern-specific tier，不使用一个全局数值：

- `Owner`: 可在 Scope 与 Guardrails 内决定该 concern。
- `Advisor`: 提供 recommendation 与 evidence；不能单独决定 conflict。
- `Gate`: 检查一个 named Guardrail；gate 未满足时，Coordinator 必须解决或准确披露，不能把它作为低权重意见忽略。

Guardrail 与 Priority MUST 分开。不可接受的 behavior regression、permission violation 或 safety failure 属于 Guardrail；只有可以合法交换的目标才进入 Priority。数值 weight MAY 只用于同层、可交换且有共同量纲的 soft objectives，不得跨过 Guardrail。

## Lead Projection

- `Human`: Mandate 只实现已经由 human 确定的 direction；新的 material cross-concern judgment MUST 带 recommendation 交回 human。
- `Shared`: Delegate 提供独立 recommendation、evidence 与 challenge；material cross-concern conflict 由 Coordinator 带回共同收敛。
- `Agent`: Coordinator 使用 Guardrails、Authority 与 Priority 解决 cross-concern conflict；只有 non-delegable gate 交回 human。

Lead 决定 Coordinator 如何处理 unresolved conflict，不改变 Delegate 的 permissions，也不把 Coordinator 的 response ownership 转给任何 Delegate。

## Composition

1. Coordinator 先列出 task-wide Guardrails 与 soft Priority，确保 hard invariant 没有被写进可交换排序。
2. 按 concern 拆分 Authority；同一个 Delegate MAY 在一个 concern 是 Owner、在另一个 concern 是 Advisor。
3. 为每个 Delegate 写出最小 Mandate，并明确 Scope 与 Escalate；避免复制与该 Delegate 无关的完整 task history。
4. 合并结果时先检查 Guardrails，再尊重 concern Owner，最后按 Priority 裁决合法 trade-off。
5. Delegate disagreement 跨越 concern ownership、挑战 Guardrail 或暴露 priority 缺口时，Coordinator 按 active Lead 处理，不通过多数票或未声明的全局 rank 静默决定。
6. Mandate choice 产生 veto、改变已表达 priority 或实质改变交付结果时，Coordinator MUST 向 human 披露；ordinary task split 不需要逐项 narrate。

## Examples

New feature：

```text
Guardrails: existing behavior, safety, explicit scope
Priority: functional outcome > architectural elegance
Authority:
- implementation: Owner(feature behavior)
- architecture: Advisor(structure)
- verification: Gate(regression)
```

Refactor：

```text
Guardrails: observable behavior unchanged
Priority: architecture > delivery speed
Authority:
- architecture: Owner(boundaries and seams)
- implementation: Owner(local mechanics)
- verification: Gate(behavior preservation)
```

“observable behavior unchanged” 是 Guardrail，不是低权重的 functionality objective；architecture 只能在该 gate 内被优化。
