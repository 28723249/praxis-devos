## Why

当前 `praxis-devos setup` 命令采用纯命令行参数模式，要求用户在首次使用时掌握所有选项的语义与正确组合方式。对于新用户而言，在不阅读文档的情况下完成正确的 agent 选择、project-dir 设置、doctor 检查序列，是一个不必要的认知负担。交互式 wizard 可以把「做什么」和「怎么用」分离：用户只需要回答几个高层的意图问题（我要为哪个 agent 启用？我想快速试用还是正式接入团队？），wizard 自动推导出正确的 flag 组合并引导完成初始验证。

## What Changes

- 新增一个 `setup --wizard` 入口，替代 `setup` 的直接参数模式，提供交互式问答引导。
- wizard 分步骤收集：agent 选择、项目路径、是否启用多 agent、是否跳过 doctor 初始检查。
- wizard 根据答案生成对应的 `setup` 命令行参数，执行完成后自动运行 `doctor --strict` 进行验证。
- wizard 结果可预览（"我将运行：`npx praxis-devos setup --agent opencode --project-dir /path`"），用户确认后再执行，支持 dry-run 模式。
- 保留原有 `setup` 的所有直接参数模式不变，wizard 是附加入口而非替代。

## Capabilities

### New Capabilities
- `setup-wizard`: 交互式 setup 引导能力，通过问答收集用户意图，自动生成并执行正确的 setup 命令序列。

### Modified Capabilities
- 无（现有 setup 行为不变，仅新增入口路径）

## Impact

- 新增 `src/core/runtime/setup-wizard.js`，承载 wizard 逻辑与交互流。
- CLI 入口 `bin/praxis-devos.js` 增加 `--wizard` flag 检测与路由。
- wizard 交互文本统一管理，便于后续国际化扩展。
- 不修改现有 `setup` 的核心逻辑与验证契约。

## Docs Impact

- change-blackbox: yes
- change-api: no
- project-api-sync: no
- surfaces: no
- project-overview: no
- module-map: no
- modules: none
- notes: 本次变更主要新增交互式引导入口，不涉及对外 API 或现有命令行为变化
