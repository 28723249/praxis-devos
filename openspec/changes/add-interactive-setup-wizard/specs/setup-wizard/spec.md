## ADDED Requirements

### Requirement: setup wizard SHALL provide an interactive Q&A flow for setup configuration

setup 命令 MUST 提供 `--wizard` 入口，通过交互式问答引导用户完成 setup 配置。wizard MUST 分步骤收集 agent 选择、项目路径等必要信息，每步提供默认值，用户可直接回车确认。wizard SHALL NOT 要求用户预先掌握 CLI 参数语义。

#### Scenario: wizard 三步问答正常完成
- **WHEN** 用户运行 `npx praxis-devos setup --wizard`
- **THEN** wizard MUST 依次提问：agent 选择、项目路径、确认预览
- **AND** 每步 MUST 提供默认值，用户回车表示接受默认值
- **AND** 最终显示将执行的完整命令供用户确认

#### Scenario: wizard 命令预览与确认
- **WHEN** wizard 完成问答并显示预览命令
- **THEN** 用户必须显式确认（yes/y）后才执行
- **AND** 若用户拒绝，MUST 退出而不执行任何 setup 操作

### Requirement: wizard output SHALL be previewable before execution

wizard MUST 支持 dry-run 模式，在该模式下仅展示将执行的命令而不实际执行。用户 MUST 能在预览阶段发现配置错误并重新回答问题。

#### Scenario: dry-run 模式仅预览命令
- **WHEN** 用户运行 `npx praxis-devos setup --wizard --dry-run`
- **THEN** wizard MUST 完成全部问答并显示预览命令
- **AND** 不得实际执行 setup 或 doctor 命令
- **AND** 退出码 MUST 为 0

#### Scenario: dry-run 与实际执行行为一致
- **WHEN** wizard 使用相同答案在 dry-run 和非 dry-run 模式下运行
- **THEN** 非 dry-run 模式 MUST 执行与预览命令完全相同的 setup 操作

### Requirement: wizard SHALL automatically run doctor --strict after successful setup

wizard 在 setup 成功完成后 MUST 自动执行 `doctor --strict` 进行验证。若验证失败，wizard MUST 输出失败原因并给出重试建议，但不自动重试。

#### Scenario: setup 成功后自动验证
- **WHEN** wizard 引导的 setup 成功完成
- **THEN** wizard MUST 自动运行 `doctor --strict`
- **AND** 若检查失败，MUST 输出具体的失败原因
- **AND** wizard MUST 给出重试建议（如"运行 `npx praxis-devos doctor --strict` 手动检查"）

#### Scenario: setup 本身失败时跳过 doctor
- **WHEN** wizard 执行的 setup 本身失败（非 doctor 检查失败，而是 setup 逻辑失败）
- **THEN** wizard MUST 直接报告 setup 失败原因
- **AND** 不得继续运行 doctor

### Requirement: wizard SHALL preserve existing setup behavior

wizard MUST 仅作为 setup 的附加入口，不修改 `setup` 命令的核心逻辑与验证契约。直接使用 `setup` 参数模式的行为 MUST 保持完全不变。

#### Scenario: 直接参数模式不受 wizard 影响
- **WHEN** 用户运行 `npx praxis-devos setup --agent opencode --project-dir /path`
- **THEN** 该命令 MUST 以完全相同的方式执行
- **AND** wizard 的存在 MUST 不改变任何 flag 的行为

### Requirement: wizard text SHALL be externalized for i18n

wizard 所有交互文本 MUST 集中管理在 `src/core/runtime/setup-wizard-text.js`，wizard 函数本身不包含硬编码显示字符串。

#### Scenario: 交互文本集中管理
- **WHEN** 实现者需要修改 wizard 中的任何显示文本
- **THEN** 修改 MUST 只需涉及 `src/core/runtime/setup-wizard-text.js`
- **AND** 不得在 `setup-wizard.js` 内硬编码任何用户可见字符串
