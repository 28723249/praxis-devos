# Praxis DevOS 使用方式与优势说明

本文用于给团队同事介绍 Praxis DevOS 的推荐使用方式、核心价值，以及几个关键设计选择背后的原因。

这份说明不只回答“怎么用”，更回答下面几个更关键的问题：

- 我们到底在解决什么协作问题
- 为什么要有 OpenSpec
- 为什么要有 SuperPowers
- 为什么不能让两套体系各跑各的，而必须融合
- 为什么 Praxis DevOS 选择 4 阶段作为默认工作流，而不是直接暴露 expanded / 6 阶段流程

## 一、我们到底在解决什么问题

如果只看单次对话，今天的大模型 agent 已经很强了。

但一旦进入团队协作和持续迭代，问题会很快出现：

- 需求澄清、方案比较、任务拆解、验证结果，常常散在聊天记录里
- 不同 agent 都很能干，但每个人推进 change 的方式不一样
- 做完一个 change 之后，很难快速回答：
  - 这个 change 的目标是什么
  - 现在做到了哪一步
  - 哪些任务完成了，哪些没完成
  - 为什么当时选了这个方案
  - 哪些结论被沉淀了，哪些还停留在对话里

所以我们缺的并不只是“更强的单点能力”，而是：

- 一条统一的 change 主流程
- 一套稳定的 artifacts 结构
- 一种对多 agent 都成立的协作契约
- 一种既能治理 change、又不牺牲执行质量的工作方式

Praxis DevOS 解决的就是这一层问题。

## 二、一句话理解 OpenSpec、SuperPowers 和 Praxis DevOS

可以用一句话先把三者关系讲清楚：

> OpenSpec 管 change lifecycle，SuperPowers 管每一步怎么高质量完成，Praxis DevOS 负责把两者融合成一套团队可落地的默认工作流。

换一种更容易记的说法：

- OpenSpec：解决“现在在做哪一个 change，它处于什么阶段”
- SuperPowers：解决“当前这一步怎样做得更专业、更稳”
- Praxis DevOS：解决“把治理层和执行层稳定装配给不同 agent，并收敛成统一体验”

这也是 Praxis DevOS 和“只是安装 OpenSpec”之间最关键的区别。

## 三、推荐使用方式

Praxis DevOS 的推荐入口很简单。

### 1. 初始化项目

在目标项目目录中执行：

```bash
praxis-devos setup --agent codex
```

或在多 agent 项目中执行：

```bash
praxis-devos setup --agents opencode,codex,claude
```

`setup` 的意义，是把原本分散的工作统一收敛到一个入口：

- OpenSpec 初始化
- agent 适配
- workflow assets 投放
- 规则同步

### 2. 日常同步

当 Praxis DevOS 版本升级、项目规则更新、或者需要刷新 agent 适配时，执行：

```bash
praxis-devos sync --agent codex
```

或：

```bash
praxis-devos sync --agents opencode,codex,claude
```

它负责：

- 刷新项目内 managed adapters
- 刷新用户侧可发现的 skills / commands
- 保证项目仍然符合 Praxis DevOS 的 workflow contract

### 3. 健康检查

```bash
praxis-devos doctor --strict
```

它用于确认：

- OpenSpec runtime 可用
- agent 依赖正常
- skill / command 投放正常
- 当前项目没有明显的 workflow 漂移

### 4. 日常工作流

Praxis DevOS 默认推荐围绕 4 个节点开展工作：

- `/opsx:explore`
- `/opsx:propose`
- `/opsx:apply`
- `/opsx:archive`

它对应一个 change 的完整生命周期：

```text
explore -> propose -> apply -> archive
```

## 四、为什么要有 OpenSpec，为什么要有 SuperPowers，为什么一定要融合

这是理解 Praxis DevOS 的核心。

### 1. 为什么要有 OpenSpec

OpenSpec 解决的是治理问题，不是单点执行问题。

它的核心价值在于：

- 把 change 作为一等公民管理
- 给 change 一个明确的生命周期
- 固定 proposal、design、tasks、spec、archive 这些 artifacts 的位置和关系
- 给团队一个统一的阶段语义和状态视图

也就是说，OpenSpec 管的是：

> 这件事怎么被管理。

### 2. 为什么要有 SuperPowers

SuperPowers 解决的是执行问题。

它的核心价值在于把每一步做得更专业、更有方法：

- 在动手前先澄清需求和范围
- 在实现前做任务展开和方案收敛
- 在出问题时先找根因再修
- 在声称完成前跑真实验证

也就是说，SuperPowers 管的是：

> 这一步怎么做得更好。

### 3. 为什么一定要融合

如果只是把 OpenSpec 和 SuperPowers 并排放进一个项目里，而不规定主从关系，结果通常不是“能力叠加”，而是“两套系统争夺主动权”。

最常见的问题有三个。

#### 第一，两边会争夺流程主线

OpenSpec 会定义 change lifecycle。  
SuperPowers 也有自己从设计、计划、实现到收尾的方法链路。

如果没有融合规则，用户会不断遇到这些问题：

- 现在应该先走 OpenSpec propose，还是先走 SuperPowers 的 planning
- 当前输出应该写进 change artifacts，还是写进另一棵文档树
- 验证结果应该挂在当前 change 上，还是停留在一次执行记录里

最后就是两套流程同时指挥用户。

#### 第二，两边会各写各的文档

这是最实际的问题。

不融合时，常见情况是：

- OpenSpec 写一套 `proposal/design/tasks/spec`
- SuperPowers 又写一套 design doc、plan doc、review 输出
- 两边内容相近，但不完全一致
- 最后谁是准的，团队说不清楚

结果不是信息更完整，而是事实来源分裂。

#### 第三，两边会走各自的路

一部分工作按 OpenSpec change 在推进，另一部分工作按 SuperPowers 自己的文档树和方法链在推进。

短期看像是都在产出，长期会出现：

- 状态不同步
- 阶段边界混乱
- 文档归属不清
- 历史难以追踪
- 团队成员不知道该跟哪条线

这就是为什么融合不是“锦上添花”，而是必要条件。

### 4. 为什么二者缺一不可

OpenSpec 和 SuperPowers 各自都重要，但任何一边单独拿出来，都不够。

#### 只有 OpenSpec，不够

如果只有 OpenSpec，团队会得到：

- 生命周期
- artifact 结构
- change 状态管理

但缺少的是：

- 需求澄清的方法
- 任务展开的方法
- 调试和回归的方法
- 验证和收尾的方法

也就是说，治理骨架有了，但执行质量没有被系统性增强。

#### 只有 SuperPowers，也不够

如果只有 SuperPowers，团队会得到很多很强的执行能力，但仍然缺少：

- 统一的 change lifecycle
- 稳定的 artifacts 目录和归属
- 明确的阶段 gate
- 可追踪的 change 历史和状态

也就是说，每一步可能都做得不错，但整个项目仍然容易回到“想到哪做到哪”。

#### 所以正确关系是

- OpenSpec 提供治理骨架
- SuperPowers 提供执行能力
- Praxis DevOS 负责把两者融合成一套统一、稳定、可教学的默认工作流

一句话总结就是：

> OpenSpec 决定“现在在哪个阶段”，SuperPowers 帮助“把这个阶段做对、做好、做扎实”。

## 五、OpenSpec 在 Praxis DevOS 里具体承担什么能力

在 Praxis DevOS 里，OpenSpec 不是单纯的“文档目录”，它至少承担 4 类能力：

| 能力 | 作用 |
|---|---|
| 生命周期管理 | 把一个 change 从 explore、propose、apply 推进到 archive |
| artifacts 治理 | 固定 proposal、design、tasks、spec、archive 的目录和关系 |
| 阶段 gate | 约束什么时候该继续实现，什么时候该先补 proposal、先验证、先收口 |
| 多 agent 协作契约 | 给不同 agent 一套统一的 stage contract，而不是各自发明流程 |

所以 OpenSpec 更像项目级治理层，而不是单次任务助手。

## 六、4 阶段分别在做什么

Praxis DevOS 当前重点讲 4 阶段，因为它已经覆盖大多数团队 change 的完整生命周期。

| 阶段 | 这一阶段做什么 | 典型融合能力 |
|---|---|---|
| `explore` | 澄清需求、问题背景、范围、约束，识别 open questions，判断是不是要进入 proposal 流 | `brainstorming`、影响面分析、上下文阅读 |
| `propose` | 收敛方案，确定 change target、边界和不做什么，产出 proposal、design、tasks、必要 spec 变更 | planning、artifact generation、option comparison |
| `apply` | 按 change contract 实现代码或文档改动，调试、测试、验证、回归检查 | debugging、TDD、review、verification |
| `archive` | 确认 change 完成，记录验证结果，归档 change，沉淀上下文与决策 | readiness checks、docs refresh、final checks |

如果用更口语的方式讲，可以理解成：

- `explore`：先把问题想清楚
- `propose`：把方案和约束固化下来
- `apply`：在受控上下文里把 change 做出来
- `archive`：把 change 收口，不让经验散在聊天记录里

## 七、结合当前项目，4 阶段里融入了哪些 SuperPowers 能力

在 `praxis-devos` 当前项目里，可以这样给同事解释：

| OpenSpec 阶段 | 在当前项目里主要关注什么 | 融入的 SuperPowers 能力 |
|---|---|---|
| `explore` | 判断问题落点属于 CLI orchestration、agent projection、OpenSpec overlay，还是项目规则本身；厘清是局部修复还是跨模块 change | `brainstorming`、`change-impact-analysis`、codemap reading |
| `propose` | 把方案写进 `openspec/changes/<change>/`，明确会改哪些目录，例如 `src/core/`、`src/projection/`、`assets/`、`docs/` | planning、artifact generation、option comparison |
| `apply` | 按 change contract 实现，期间完成调试、测试、验证，并控制回归风险 | `systematic-debugging`、`test-driven-development`、`verification-before-completion`、code review |
| `archive` | 把 change 的结果、验证证据、最终沉淀一起收口，避免只留在对话里 | release-readiness、docs refresh、final checks |

这里要特别强调一点：

右侧这些能力并不是为了替代 OpenSpec 阶段，而是嵌在阶段内部，帮助每个阶段做得更扎实。

也就是说，用户看到的是一条统一主流程，内部运行的是更丰富的执行方法。

## 八、为什么 Praxis DevOS 选择 4 阶段，而不是默认 6 阶段

这是 Praxis DevOS 的第一个关键设计选择。

### 先说结论

Praxis DevOS 选择 4 阶段，不是因为 6 阶段没有价值，而是因为 4 阶段更适合作为默认产品工作流。

### 4 阶段和 6 阶段的本质差别

4 阶段：

- `explore`
- `propose`
- `apply`
- `archive`

expanded / 6 阶段可以理解为把 proposal 推进、verify、sync 等内部动作进一步拆成显式节点：

- `explore`
- `new / continue / ff`
- `apply`
- `verify`
- `sync`
- `archive`

两者的差别，不在于 6 阶段拥有全新能力，而在于 6 阶段把更多内部步骤暴露成了用户可见的独立节点。

### 为什么我们重点讲 4 阶段

#### 1. 4 阶段已经覆盖完整生命周期

对于大多数 change，`explore -> propose -> apply -> archive` 已经足够完整。

6 阶段更多是显式拆分，不是在补生命周期短板。

#### 2. 4 阶段更容易理解和路由

用户通常很容易判断自己当前在哪一步：

- 还在想：`explore`
- 要定义 change：`propose`
- 要开始做：`apply`
- 要结束并沉淀：`archive`

如果拆到 6 阶段，用户还要额外理解：

- 现在应该 `new`、`continue` 还是 `ff`
- `verify` 要不要独立执行
- `sync` 和 `archive` 的边界是什么

这对高级用户有价值，但对大多数团队会增加流程摩擦。

#### 3. 4 阶段更适合嵌入式 SuperPowers

Praxis DevOS 的设计不是把每种能力都暴露成一个单独节点，而是把能力嵌进现有 stage 内部。

因此：

- `propose` 内部可以做 clarification、planning、artifact generation
- `apply` 内部可以做 debugging、testing、verification
- `archive` 内部可以做 final checks 和同步相关处理

这让 4 阶段成为一个简洁但不弱化能力的产品表层。

#### 4. 4 阶段更适合团队教学和默认协作

Praxis DevOS 的目标不是给少数高手提供最细粒度的协议控制，而是给团队提供一套统一、稳定、可执行、容易教学的默认流程。

从这个目标看，4 阶段明显更合适。

### 6 阶段为什么只简单带过

6 阶段不是错误，它更像 expanded 视图或高级模式。

它适合：

- 需要把 `verify` 作为独立 gate 的团队
- 需要把 `sync` 作为显式审计步骤的场景
- 更强调协议显式性和流程编排的高级用户

但 Praxis DevOS 当前不把它作为默认体验，因为我们更关心：

- 默认入口是否统一
- 用户是否容易路由
- stage contract 是否稳定
- 多 agent 团队是否容易协作

## 九、Praxis DevOS 的核心优势

前面这些设计，最后会收敛成几个非常清晰的产品优势。

### 1. 给团队提供统一工作流，而不是让每个 agent 各玩各的

Praxis DevOS 的价值不只是“把 OpenSpec 装上去”，而是让不同 agent 在同一个项目里遵循同一套 workflow contract。

这意味着：

- 不同 agent 的协作语义尽量一致
- 项目成员更容易理解当前 change 处于哪个阶段
- 项目规则不会因为使用的 agent 不同而分裂

### 2. 对外流程简单，对内执行能力丰富

Praxis DevOS 对外只暴露 4 个工作流节点，但每个节点内部仍然可以嵌入丰富的执行能力。

这让用户得到的是：

- 简洁的入口
- 稳定的主流程
- 不被牺牲的执行质量

而不是一个“看起来简单，其实能力被削弱”的流程。

### 3. 降低团队 onboarding 成本

如果直接让用户面对 upstream OpenSpec 的全部自由度，团队成员往往还需要自行理解：

- 该什么时候 propose
- 什么时候 apply
- verify 是否单独跑
- sync 是否要显式执行
- 多 agent 项目里哪个目录里的规则在生效

Praxis DevOS 通过统一入口和统一投放，把这些复杂性尽量收敛掉。

### 4. 避免两套体系互相打架

这也是非常实际的优势。

Praxis DevOS 不只是“同时支持 OpenSpec 和 SuperPowers”，而是明确规定：

- OpenSpec 是外层主流程
- SuperPowers 是内层执行能力
- 正式产物归属当前 change
- 用户只面对一套主流程，而不是两套并行 workflow

这避免了：

- 两边争夺主动权
- 两边各写各的文档
- 两边各走各的路

### 5. 更适合长期治理和升级

Praxis DevOS 的设计目标之一，是让 workflow 升级、规则演进和多 agent 协作都可控。

因此它更强调：

- 统一 workflow 入口
- 统一规则来源
- 统一投放方式
- 统一升级路径

而不是把更多自由度直接暴露给最终用户。

## 十、对同事介绍时可以怎么一句话概括

如果要对同事快速介绍，可以直接用下面这句话：

> Praxis DevOS 不是简单把 OpenSpec 装到项目里，而是在 OpenSpec 的 change 治理之上，融合 SuperPowers 的执行能力，收敛出一套更适合团队协作的 4 阶段默认工作流。

如果要再展开一层，可以继续补一句：

> 它保留 OpenSpec，是因为团队需要统一的 lifecycle 和 artifacts；它保留 SuperPowers，是因为每个阶段仍然需要高质量的方法论；它把二者融合，是为了避免两套系统争夺主线、重复写文档、各走各的流程。

## 十一、总结

Praxis DevOS 的核心价值，不只是“能跑 OpenSpec”，也不只是“能接入 SuperPowers”，而是：

- 用 OpenSpec 提供 change 治理骨架
- 用 SuperPowers 提供阶段内部的执行能力
- 把两者融合成一条统一主流程
- 用 4 阶段而不是默认 6 阶段，降低路由成本和教学成本
- 让多 agent 项目获得统一、稳定、可演进的协作方式

所以，对 Praxis DevOS 来说：

- OpenSpec 不能少
- SuperPowers 不能少
- 融合不能少

这三者一起，才构成它真正的产品价值。
