## PRAXIS_DEVOS_OVERLAY

Praxis 提案阶段约束：

- 当前唯一可见 flow 是 `opsx-propose`；内部能力不得宣布第二条 workflow。
- 输出只写回当前 change / 当前阶段产物；不得创建 `docs/superpowers/...`。

Stage hooks:

- 进入 propose 时先看分支；若在 `main`/`master`，建议先用 `using-git-worktrees` 建隔离工作区。
- 请求仍模糊或 open questions 很多时，内部调用 `brainstorming`。
- 项目 docs 已存在时，广泛扫仓库前先读 docs context pack：`docs/surfaces.yaml`、`docs/codemaps/project-overview.md`；多模块项目再读 `docs/codemaps/module-map.md`；仅在路由明确时读 `docs/codemaps/modules/<artifactId>.md`。
- 生成或修改 OpenSpec artifacts 时，遵守 `openspec/config.yaml` 的 artifact language policy。
- 在 `tasks.md` 中加入统一 docs delivery task，并在 proposal / design 中记录简短 `Docs Impact`。
- 设计决策、任务拆分、范围变化都写回当前 change；若仍有关键歧义或缺上下文，先内部调用 `brainstorming` 再继续。
