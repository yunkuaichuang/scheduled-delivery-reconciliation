# Scheduled Delivery Reconciliation

Reconcile scheduled delivery state: treat scheduler success as a claim, mark delivered only after the destination confirms it, and backfill missed periods without duplicating them.

## What's inside

- `SKILL.md` — the skill itself: rules and workflow an AI agent (or a human) can follow step by step.
## Example

A daily job reports success but today's item is missing at the destination. Correct the delivered marker back, backfill that period once, then verify it in the destination.

## Usage

Copy `SKILL.md` into your agent's skills directory, or paste its contents into your agent's instructions, then ask the agent to follow it for the task at hand.

```bash
git clone https://github.com/yunkuaichuang/scheduled-delivery-reconciliation.git
```

## License

MIT — see [LICENSE](LICENSE).

---

# Scheduled Delivery Reconciliation（中文说明）

对账定时投递状态：调度器报成功只是声明，目标端确认收到后才标记已投递，补投漏掉的周期且不重复。

## 内容

- `SKILL.md` — 技能本体：AI 代理（或人）可逐步执行的规则与工作流。
## 示例

每日任务报成功但目标端缺今天的内容时，先把已投递标记改回真实状态，补投该周期一次，再到目标端核对。

## 使用

把 `SKILL.md` 放入你的代理技能目录，或将其内容粘贴进代理指令，然后让代理按它执行对应任务。

```bash
git clone https://github.com/yunkuaichuang/scheduled-delivery-reconciliation.git
```

## 许可证

MIT — 见 [LICENSE](LICENSE)。

---

Part of the open skill library maintained at [yunkuaichuang.com](https://yunkuaichuang.com?utm_source=github&utm_medium=readme&utm_campaign=scheduled-delivery-reconciliation).
