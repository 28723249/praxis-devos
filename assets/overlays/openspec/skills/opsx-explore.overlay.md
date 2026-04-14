## PRAXIS_DEVOS_OVERLAY

面向 Praxis 的嵌入式约束：

- 当前唯一可见 flow 是 `opsx-explore`；内部能力不得宣布第二条 workflow。
- 输出只写回当前 change / 当前阶段产物；不得创建 `docs/superpowers/...`。

Stage hooks:

- 范围不清、open questions 未收敛、或需要比较方案时，内部调用 `brainstorming`。
- 结论明确时，写回 `proposal.md`、`design.md`、`tasks.md` 或相关 spec，并遵守 `openspec/config.yaml` 的 artifact language policy；未声明时沿用当前 change 主语言。
- 用户仍在探索时，留在 `explore`。
- After `openspec list --json`，如果问题仍是歧义、分歧或约束缺失，继续在当前 flow 内部调用 `brainstorming`。
