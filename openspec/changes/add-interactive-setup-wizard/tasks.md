## 1. 建立 setup-wizard 基础结构

- [ ] 1.1 创建 `src/core/runtime/setup-wizard.js` 骨架，实现 `setupWizard()` 入口函数，接收 `wizardDryRun` 参数控制是否实际执行
- [ ] 1.2 创建 `src/core/runtime/setup-wizard-text.js`，集中管理所有交互文本（问题、提示、确认信息），以对象结构导出

## 2. 实现 CLI 入口路由

- [ ] 2.1 修改 `bin/praxis-devos.js`，增加 `--wizard` flag 检测，检测到时调用 `setupWizard()` 而非直接执行 setup
- [ ] 2.2 修改 `bin/praxis-devos.js`，增加 `--dry-run` flag，将其传递给 wizard

## 3. 实现 wizard 三步问答逻辑

- [ ] 3.1 实现 agent 选择步骤：多选一或多（opencode / codex / claude / copilot），提供默认值 `[opencode]`
- [ ] 3.2 实现 project-dir 步骤：询问项目路径，提供默认值 `process.cwd()`
- [ ] 3.3 实现确认预览步骤：显示 "我将运行：`npx praxis-devos setup --agent xxx --project-dir yyy`"，要求用户输入 yes/y 确认
- [ ] 3.4 若用户在任意步骤输入退出指令（如 q / quit / Ctrl+C），wizard MUST 干净退出，不执行任何操作

## 4. 实现 wizard 命令预览与执行

- [ ] 4.1 wizard 根据答案生成对应 setup 命令参数，拼接完整命令字符串并展示给用户预览
- [ ] 4.2 非 dry-run 模式下，用户确认后调用现有 `setup` 函数执行实际配置
- [ ] 4.3 确保 wizard 生成的参数与直接调用 `setup` 的参数行为完全一致

## 5. 实现 setup 成功后的 doctor 自动验证

- [ ] 5.1 setup 成功后自动执行 `doctor --strict`
- [ ] 5.2 doctor 失败时输出失败原因与重试建议，不得自动重试
- [ ] 5.3 setup 本身失败时直接报告失败原因，跳过 doctor 执行

## 6. 编写单元测试

- [ ] 6.1 为 `setupWizard()` 编写测试：覆盖默认值处理、三步问答正常完成、用户拒绝确认、dry-run 模式
- [ ] 6.2 为 `setup-wizard-text.js` 的文本结构编写测试，确保所有文本字段非空
- [ ] 6.3 将新测试纳入现有 `node --test` 流程

## 7. 变更级黑盒测试文档

> blocked-by: 5

- [ ] 7.1 生成 `openspec/changes/add-interactive-setup-wizard/blackbox-test.md`，描述 setup wizard 的黑盒行为契约与验收场景
