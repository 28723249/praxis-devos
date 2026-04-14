# OpenSpec × Superpowers 协作指南

> 这份文档描述的是 `praxis-devos` 当前仓库里已经落地的协作方式：
> OpenSpec 保持为用户可见的主流程，Superpowers 以嵌入能力的形式在各阶段内部提供方法支持。

---

## 一、先看当前实现，不看理想形态

当前代码库做的事情很克制：

- `praxis-devos` 是 harness 和 projection 层，不负责在 JS 里生成人类可读内容
- 用户可见流程仍然只有 `opsx-explore`、`opsx-propose`、`opsx-apply`、`opsx-archive`
- Superpowers 通过 OpenSpec skill overlay 被嵌入到这些阶段内部
- 阶段内产物归属当前 change，不再创建 `docs/superpowers/...` 这样的并行文档树

这和“把整条 Superpowers 流程完整外显出来”不是一回事。当前仓库投放的是：

1. OpenSpec upstream skill
2. Praxis DevOS overlay
3. 项目级 managed entry 规则
4. agent-specific projection

所以本文档只记录“现在代码里显式接线的行为”，不把潜在可用但未写入 overlay 的能力当成既定事实。

---

## 二、架构分层

```text
┌──────────────────────────────────────────────────────┐
│ 用户可见流程层                                       │
│ opsx-explore -> opsx-propose -> opsx-apply -> opsx-archive │
└───────────────────────┬──────────────────────────────┘
                        │
                        │ overlay 约束与阶段 hook
                        │
┌───────────────────────▼──────────────────────────────┐
│ 嵌入式 Superpowers 方法层                            │
│ brainstorming / using-git-worktrees / TDD /         │
│ systematic-debugging / verification / docs skills   │
└───────────────────────┬──────────────────────────────┘
                        │
                        │ projection + managed adapters
                        │
┌───────────────────────▼──────────────────────────────┐
│ praxis-devos scaffold                                │
│ src/core/  src/projection/  src/templates/  assets/  │
└──────────────────────────────────────────────────────┘
```

**当前实现里的核心边界**：

- OpenSpec 决定“现在处于哪个阶段”
- overlay 决定“该阶段允许怎样调用 Superpowers”
- scaffold 负责投放、同步、检查和约束，不负责替代 skill 生成文档内容

---

## 三、阶段协作映射

### 1. `opsx-explore`

**当前 overlay 明确接线的能力**

- `brainstorming`：当 scope 不清、存在 open questions、或者需要比较多种方案时，内部调用

**当前约束**

- 仍然只对用户呈现 `explore`
- 如果讨论已经绑定到某个 change，结论写回当前 change artifacts
- 不创建 `docs/superpowers/...`
- 需要遵守 `openspec/config.yaml` 中的 artifact 语言策略；没有配置时，延续该 change 已有的主语言

**用户可见输出**

- 问题拆解
- 方案比较
- 约束澄清
- 写回 `proposal.md`、`design.md`、`tasks.md` 或相关 spec 的结果

**不要写成当前已实现的内容**

- 不要写成 explore 会自动开启第二条 brainstorming 流程
- 不要写成 explore 会单独产出另一套 Superpowers 文档

---

### 2. `opsx-propose`

**当前 overlay 明确接线的能力**

- `using-git-worktrees`：在 propose 入口，如果当前分支是 `main` 或 `master`，建议先建隔离 workspace
- `brainstorming`：当需求仍模糊、约束缺失或方案分歧较大时，内部调用

**当前阶段还会做的事情**

- 如果项目 docs 已存在，优先读取 docs context pack，而不是直接大范围扫仓库
  - 必读 `docs/surfaces.yaml`
  - 必读 `docs/codemaps/project-overview.md`
  - 多模块项目按需读 `docs/codemaps/module-map.md`
  - 可以精确路由时再读 `docs/codemaps/modules/<artifactId>.md`
- 读取 `openspec/config.yaml` 中的 `praxis_devos.docs_tasks` 策略
- 生成 proposal/design/tasks 时写入简短的 `Docs Impact`
- 根据 docs policy 决定是否向 `tasks.md` 注入：
  - `blackbox-test.md`
  - `api-doc.md`
  - 后续 `docs/reference/api.md` 的稳定 API sync 任务

**当前代码层面的真实状态**

- propose overlay 没有把 `requesting-code-review` 写成当前阶段的显式 hook
- 所以“提案完成后强制做一次 proposal review”不应再写成当前实现事实

---

### 3. `opsx-apply`

这是当前 overlay 描述最完整的阶段，但也要注意区分“建议/优先”与“强制”。

**当前 overlay 明确接线的能力**

- 任务过粗时：采用 task-local micro-plan
- 有可测试新逻辑时：优先内部使用 `test-driven-development`
- 遇到 bug、测试失败、回归或异常时：内部使用 `systematic-debugging`
- 完成前：内部使用 `verification-before-completion`
- 全部任务完成并验证通过后：建议用户运行 `finishing-a-development-branch`

**当前阶段的 docs 路由**

- 如果项目 docs 存在，先构建 docs context pack
- `tasks.md` 是执行权威来源
- 如果 `tasks.md` 明确列出 docs 任务，则在实现稳定后执行：
  - `blackbox-test.md` -> `devos-change-docs mode=change-blackbox`
  - `api-doc.md` -> `devos-change-docs mode=change-api`
- 如果 `tasks.md` 列出了 docs refresh 任务，则完成前执行 `devos-docs mode=refresh`

**当前约束**

- micro-plan 默认只存在于执行上下文，不写回 `tasks.md`
- OpenSpec 外层任务状态仍然权威；micro-step 没做完就不能把外层任务勾成 `[x]`
- 所有计划、状态、验证证据都留在当前 change 语境内
- 不创建 `docs/superpowers/...`

**需要特别纠正的旧说法**

- `test-driven-development` 不是“所有代码任务强制”
- `subagent-driven-development` 不是当前 overlay 里显式接线的 apply 能力
- `executing-plans` 也不是当前 overlay 里声明的 fallback hook
- `requesting-code-review` 在当前 apply overlay 中是“完成后可考虑运行”，不是文档里之前写的“强制 gate”

---

### 4. `opsx-archive`

**当前 overlay 明确接线的能力**

- `verification-before-completion`：归档前的内部验证

**当前阶段检查点**

- 确认 artifacts、tasks 和验证证据足够支持归档
- 如果 `tasks.md` 里列出 docs 任务，要检查这些 docs 任务是否已经完成
- 如果 `api-doc.md` 涉及兼容性或迁移风险，要确认 warning/compatibility 段存在
- 如果 delta specs 还没同步，先给出 sync assessment，再让用户决定是否先同步后归档

**当前代码层面的真实状态**

- archive overlay 没有把 `finishing-a-development-branch` 作为 archive 阶段 hook
- branch 清理和 PR/merge 决策仍然更接近 apply 完成后的建议动作

---

## 四、当前显式能力矩阵

下表只统计 overlay 或仓库文档里已经明确写出来的阶段能力，不把“理论上可内嵌”都算进去。

| 能力 | explore | propose | apply | archive | 当前语义 |
|------|---------|---------|-------|---------|----------|
| `brainstorming` | 按需 | 按需 | - | - | 澄清 scope、约束与方案分歧 |
| `using-git-worktrees` | - | 建议 | - | - | propose 入口在主分支时建议隔离工作区 |
| task-local micro-plan | - | - | 按需 | - | 仅 apply 内部执行结构，不落盘 |
| `test-driven-development` | - | - | 优先 | - | 仅适用于有可测试新逻辑的任务 |
| `systematic-debugging` | - | - | 触发时使用 | - | 遇到 bug/失败/异常先找根因 |
| `devos-change-docs` | - | - | 按 `tasks.md` | 校验其结果 | 处理 change 级 blackbox/API 文档 |
| `devos-docs` | - | docs 任务注入依据 | 按 `tasks.md` | 校验其结果 | 处理项目级 codemap / docs refresh |
| `verification-before-completion` | - | - | 完成前 | 归档前 | 以真实验证证据为准 |
| `finishing-a-development-branch` | - | - | 完成后建议 | - | 处理 merge/PR/worktree 清理 |

---

## 五、阶段门控以当前 managed entry 为准

项目模板中的 `src/templates/managed-entry.md` 目前定义的是这几类 gate：

```text
Proposal Gate
  - 进入多步实现前，Proposal Intake 必须收敛 change target / intended behavior / scope/risk / open questions
  - 如果 open questions 或方案分歧仍存在，就继续停留在 propose 或 explore

Apply Gate
  - 开始实现前，多步计划必须归属到已批准的 OpenSpec change

Execution Gate
  - 出现 bug、失败测试、异常或回归时，先做 root-cause analysis
  - 所有并行工作、子任务、输出和状态都必须归属当前 change

Completion Gate
  - 在声称完成、开 PR 或合并前，必须先完成真实验证并记录结果
```

这里要注意两点：

- managed entry 当前没有单独定义“提案 review gate”或“archive 前 branch 清理 gate”
- 文档如果要写 gate，应该优先复用这里的实际模板，而不是扩展成尚未在模板里出现的规则集

---

## 六、嵌入式能力约束协议

无论在哪个阶段，Superpowers 以嵌入模式运行时，都遵守同一套约束：

```yaml
mode: embedded
owner_flow: opsx-<stage>
visibility: internal
artifact_targets:
  - explore: current change artifacts only
  - propose/apply/archive: openspec/changes/<change>/...
must_not:
  - announce a second workflow
  - create docs/superpowers/...
  - output a second final recap
context_required:
  - current flow type
  - current change id if one exists
  - current stage goal
  - current artifact locations
  - current output constraints
```

**翻成用户视角就是**：

- 用户只能看到一个 OpenSpec 阶段
- 内部可以调用方法，但不能再冒出第二套 workflow 话术
- 结论必须回收到当前 change，而不是散落成并行文档树

---

## 七、用户可见性规则

### 用户应该看到的

| 阶段 | 用户可见内容 |
|------|--------------|
| `opsx-explore` | 问题分析、约束澄清、方案比较、回写结论 |
| `opsx-propose` | change artifacts 生成进度、Docs Impact、docs task 注入结果 |
| `opsx-apply` | 任务进度、必要的验证证据、docs 任务执行结果 |
| `opsx-archive` | 完整性检查结果、sync assessment、归档前确认 |

### 用户不应该看到的

- `Using brainstorming`
- `Using systematic-debugging`
- `Using verification-before-completion`
- “我现在切到另一个 Superpowers workflow”

### 合法开场示例

```text
当前在 opsx-propose，先收敛 proposal 里的 open questions。
当前进入 opsx-apply，开始处理 tasks.md 里的剩余任务。
Currently in opsx-archive, checking whether delta specs still need syncing.
```

---

## 八、与旧版文档相比，最重要的修正

这次对齐代码后，需要把下面这些说法视为“旧描述”，不再当作当前实现：

- 不是所有代码任务都被当前仓库强制接成 TDD gate
- propose 阶段没有显式接入“提案完成后强制 code review” hook
- apply 阶段没有显式接入 `subagent-driven-development` / `executing-plans` 这条能力链
- apply 阶段的 `requesting-code-review` 是“完成后可考虑”，不是当前 overlay 的硬门控
- archive 阶段没有把 `finishing-a-development-branch` 写成阶段 hook
- 参考路径不是 `assets/skills/opsx-*.md`，而是 upstream skill + overlay 的双层结构

---

## 九、参考文件

| 文件 | 作用 |
|------|------|
| `docs/surfaces.yaml` | 进入仓库后的首读 surface contract |
| `src/templates/managed-entry.md` | 注入用户项目的 OpenSpec + Superpowers 主约束 |
| `src/projection/skill-sources.js` | 定义 upstream skill 与 overlay 的映射关系 |
| `assets/upstream/openspec/skills/openspec-explore/SKILL.md` | OpenSpec explore upstream skill |
| `assets/upstream/openspec/skills/openspec-propose/SKILL.md` | OpenSpec propose upstream skill |
| `assets/upstream/openspec/skills/openspec-apply-change/SKILL.md` | OpenSpec apply upstream skill |
| `assets/upstream/openspec/skills/openspec-archive-change/SKILL.md` | OpenSpec archive upstream skill |
| `assets/overlays/openspec/skills/opsx-explore.overlay.md` | explore 阶段的 Praxis overlay |
| `assets/overlays/openspec/skills/opsx-propose.overlay.md` | propose 阶段的 Praxis overlay |
| `assets/overlays/openspec/skills/opsx-apply.overlay.md` | apply 阶段的 Praxis overlay |
| `assets/overlays/openspec/skills/opsx-apply/task-local-planning.md` | apply 的 task-local micro-plan 契约 |
| `assets/overlays/openspec/skills/opsx-archive.overlay.md` | archive 阶段的 Praxis overlay |
| `README.md` | 当前 CLI surface、docs workflow、projection 和职责边界 |

---

> 最后更新：2026-04-14
> 对齐范围：`docs/surfaces.yaml`、`src/templates/managed-entry.md`、`src/projection/skill-sources.js`、`assets/overlays/openspec/skills/*.overlay.md`、`README.md`
