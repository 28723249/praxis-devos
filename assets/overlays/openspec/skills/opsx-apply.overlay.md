## PRAXIS_DEVOS_OVERLAY

Praxis 执行阶段约束：

- 当前唯一可见 flow 是 `opsx-apply`；内部能力不得宣布第二条 workflow。
- 输出只写回当前 change / 当前阶段产物；不得创建 `docs/superpowers/...`。

Stage hooks:

- 当前 OpenSpec task 太粗时，编码前先拆 task-local micro-plan。Follow `./task-local-planning.md`。micro-plan 只在当前上下文临时存在；不要写回 `tasks.md`。所有 micro-step 完成且 verification passes 前，外层 OpenSpec task 不得勾选。
- 当 `tasks.md` 包含统一 docs delivery task 时，在实现稳定后结合 `Docs Impact` 和实际变更决定文档交付：
  - 需要 blackbox 文档时，invoke `devos-change-docs` with `mode=change-blackbox`
  - 需要 API 文档时，invoke `devos-change-docs` with `mode=change-api`
- Before saying work is complete, fixed, or passing, invoke `verification-before-completion` internally，并使用真实验证证据。
