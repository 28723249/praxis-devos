## Context

当前 `praxis-devos setup` 命令完全依赖命令行参数，要求用户预先掌握所有 flag 的语义与正确组合方式。新用户在不阅读文档的情况下很难完成正确的初始配置。`setup --wizard` 作为附加入口，通过交互式问答降低认知负担，同时保留原有直接参数模式的全部能力。

CLI 入口位于 `bin/praxis-devos.js`，setup 核心逻辑分散在 `src/core/runtime/` 目录。wizard 属于纯交互层，不修改核心逻辑，仅在入口层增加分支路由。

## Goals / Non-Goals

**Goals:**
- 为 `setup` 提供交互式 wizard 入口，用户只需回答高层次意图问题即可完成正确配置
- wizard 输出可预览的实际命令，用户确认后再执行，支持 dry-run 验证
- wizard 结果直接驱动 `setup` 命令执行，并自动触发 `doctor --strict` 验证
- 保留现有 `setup` 直接参数模式的全部行为，wizard 是附加入口而非替代

**Non-Goals:**
- 不修改 `setup` 核心逻辑与验证契约
- 不为 `init`、`sync`、`status` 等其他命令增加 wizard（当前仅针对 setup）
- 不在 wizard 内嵌入完整的文档或 FAQ，交互保持简洁

## Decisions

### Decision: wizard 采用独立文件 `src/core/runtime/setup-wizard.js` 承载

wizard 逻辑放在 `src/core/runtime/setup-wizard.js`，通过 `setupWizard()` 入口函数暴露。CLI 入口检测 `--wizard` flag 后调用该函数，不影响现有 `setup` 主逻辑。

**Alternatives considered:**
- 写在 `bin/praxis-devos.js` 内：最直接，但会让入口文件膨胀且混合交互与路由逻辑
- 放在 `src/core/praxis-devos.js`：该文件已承担路由职责，继续增加会扩大其负责范围

### Decision: wizard 交互文本集中管理，便于后续 i18n 扩展

所有交互文本（问题、提示、确认信息）统一放在 `src/core/runtime/setup-wizard-text.js`，以对象结构导出。wizard 函数本身不包含硬编码中文文本。

**Alternatives considered:**
- 硬编码在 wizard 内：实现最快，但后续做 i18n 时需要逐行替换
- 使用独立 i18n 库：第一版引入额外依赖成本过高，当前规模不需要

### Decision: wizard 分三步骤收集意图

1. **agent 选择**：多选一或多（opencode / codex / claude / copilot）
2. **project-dir**：默认当前目录，可自定义
3. **确认预览**：展示 "我将运行：`npx praxis-devos setup --agent xxx --project-dir yyy`"，用户确认后执行

每步提供默认值，支持一路回车完成。

**Alternatives considered:**
- 更细粒度的问题（如"是否跳过 doctor？"）：增加交互长度，第一版不需要
- 仅两步（agent + 确认预览）：project-dir 默认值已经覆盖大多数场景

### Decision: wizard 默认执行 `doctor --strict` 验证

setup 成功后自动运行 `doctor --strict`，若检查失败则输出失败原因并给出重试建议。不在 wizard 内自行实现 doctor 逻辑，而是直接调用 `doctor` 命令。

**Alternatives considered:**
- wizard 自行实现检查子集：维护成本高，且与 doctor 逻辑重复
- 让用户手动运行 doctor：体验断层，新用户可能不知道需要验证

### Decision: wizard 支持 dry-run 模式

wizard 默认先预览命令字符串，用户确认后再实际执行。通过 `wizardDryRun` 参数控制，CLI 增加 `--dry-run` flag 可单独触发预览而不执行。

**Alternatives considered:**
- 直接执行不预览：安全性低，用户看不到将要运行的命令
- 把 preview 作为独立子命令：增加 CLI 复杂度，当前规模不需要

## Risks / Trade-offs

- **[Risk] wizard 增加的交互在自动化/CI 场景下成为噪音** → **Mitigation**：`--wizard` 本身是显式 opt-in，CI/自动化脚本继续使用原有直接参数模式，两者完全独立

- **[Risk] wizard 交互文本与 setup 命令参数之间的映射若遗漏会导致行为不一致** → **Mitigation**：wizard 生成的参数直接传递给现有 `setup` 函数，不自行构造执行逻辑，确保行为一致

- **[Risk] 多 agent 选择时参数组合复杂（如 `--agents opencode,codex`）** → **Mitigation**：wizard 内多 agent 选择转换为逗号分隔字符串（`--agents opencode,codex`），与现有 CLI 参数约定一致

## Migration Plan

1. 创建 `src/core/runtime/setup-wizard.js` 骨架，实现三步问答循环
2. 创建 `src/core/runtime/setup-wizard-text.js` 承载交互文本
3. 修改 `bin/praxis-devos.js` 增加 `--wizard` flag 检测与路由
4. wizard 完成后复用现有 `doctor` 命令做验证，不重复实现检查逻辑
5. 补充单元测试覆盖三步问答、默认值处理与 dry-run 路径

## Open Questions

- wizard 是否需要支持"高级模式"（展示更多 setup 选项）？还是第一版保持简洁三步？
- 多 agent 选择时，是否需要引导用户做优先级排序？
