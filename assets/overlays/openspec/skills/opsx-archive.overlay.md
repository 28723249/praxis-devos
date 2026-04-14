## PRAXIS_DEVOS_OVERLAY

Praxis 归档阶段约束：

- 当前唯一可见 flow 是 `opsx-archive`；内部能力不得宣布第二条 workflow。
- 输出只写回当前 change / 当前阶段产物；不得创建 `docs/superpowers/...`。

Stage hooks:

- 在说 change 已可归档前，内部调用 `verification-before-completion`。
- 归档前，如变更影响项目级 docs / codemap 稳定视图，调用 `devos-docs` 的 `mode=refresh` 完成联动更新。
