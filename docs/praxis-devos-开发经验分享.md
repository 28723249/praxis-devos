# 开发经验分享：当 AI 开发变强之后，团队为什么更需要一条统一主线

本文从实际开发协作中的常见问题出发，介绍我们为什么选择将 OpenSpec 与 SuperPowers 融合到这套体系中，以及这套框架在团队协作里真正解决了什么问题。

## 一、AI 开发真正变难的地方，不是“能不能做”，而是“做完之后怎么接得住”

当单次任务越来越容易被 agent 完成之后，团队协作真正暴露出来的问题，往往集中在三个地方：

1. AI 很能写，但一个 change 做到一半时，团队已经说不清“现在到底做到哪一步了”。
2. 设计、计划、验证、review 都有了，但它们散在聊天记录和临时文档里，缺少统一归属。
3. 不同 agent 都很强，但每个人推进任务的方式不一样，最后团队节奏很难统一。
4. 文档怎么办？？？补充，文档如何更新，接口兼容性变更了怎么办？
5. AI 每次都忘，怎么解决新会话问题，外置记忆？？

这说明真正难的，不是“让 agent 更聪明”，而是：

> 当 agent 已经很强之后，怎么让团队协作不失控。

这也是这套体系想解决的核心问题。

## 二、基于OpenSpec + SuperPowers 的轻量级harness开发框架

### 1.OpenSpec 提供的是 change 治理能力

OpenSpec 解决的是治理问题。它不是单纯的文档目录，而是把 **change** 变成一等公民。

这意味着：

- change 有自己的生命周期
- change 有自己的 proposal、design、tasks、spec、archive
- change 有自己的状态，不再只是“一次聊天里顺手做了一堆事”

它解决的是团队协作里最容易被忽略的一层：

- 现在在做哪个 change
- 这个 change 现在处于什么阶段
- 做完了哪些任务
- 为什么当初选了这个方案
- 这些结论最后沉淀到哪里

所以 OpenSpec 的本质，不是“帮你多写一份文档”，而是：

> 给团队一个能追踪、能收口、能回看的 change 主线。

### 2.SuperPowers 提供的是阶段执行能力

SuperPowers 解决的是执行问题。它更像方法能力，负责把每一个阶段做得更扎实。

它擅长的是：

- 在进入某个阶段之后，怎么把事情做对、做好、做稳
- 在执行过程中，怎么降低返工、遗漏和误判

具体来说，SuperPowers 提供的是这样一类能力：

- `brainstorming`：在动手前把需求和边界想清楚
- `writing-plans`：把任务拆成可执行步骤
- `subagent-driven-development`：在有条件时，把实施、对 spec 的检查、代码质量 review 拆成受控并行的执行链路
- `executing-plans`：在没有 subagent 条件时，按计划在单会话里稳定执行
- `systematic-debugging`：出问题先找根因，不盲修
- `test-driven-development`：用测试约束实现边界
- `requesting-code-review`：在 proposal 和 apply 之后都做正式 review
- `verification-before-completion`：在说“完成”之前拿到真实验证证据

所以 SuperPowers 的价值，不是替代生命周期，而是保证：

> 每一个阶段内部，都不是草率推进，而是有方法、有质量地推进。

### 3.OpenSpec 和 SuperPowers 融合

真正有效的融合，不是把 OpenSpec 和 SuperPowers 并排摆着一起用，而是明确它们的层级关系。

OpenSpec 与 SuperPowers 是两套层级不同的系统：

```text
┌─────────────────────────────────────────────────────────┐
│                   用户可见的流程层                      │
│                                                         │
│   opsx-explore → opsx-propose → opsx-apply → opsx-archive │
│                                                         │
└──────────────────────────┬──────────────────────────────┘
                           │
                    内部方法论层（不对外宣告）
                           │
┌──────────────────────────▼──────────────────────────────┐
│                    SuperPowers 能力                     │
│                                                         │
│  brainstorming        │  using-git-worktrees            │
│  writing-plans        │  test-driven-development        │
│  subagent-driven-development  │  executing-plans        │
│  requesting-code-review       │  systematic-debugging   │
│  verification-before-completion  │  finishing-a-development-branch │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

这张图想表达的核心很简单：

> OpenSpec 回答“现在处于哪一步”，SuperPowers 回答“这一步怎么做”。

所以融合之后，应该遵守三条原则：

1. 任何时刻只保留一条对用户可见的主流程，也就是 OpenSpec 当前所在的阶段。
2. SuperPowers 作为阶段内部的方法能力运行，不单独宣告，不再额外拉出第二套流程。
3. 所有产物最终都归属当前 change，而不是散落到聊天记录、临时笔记或另一棵文档树里。

这样做之后，用户看到的永远是一条稳定主线，团队内部拿到的则是一套足够强的执行方法。

#### 3.1 两者缺一不可

只用 OpenSpec，可以得到生命周期、状态和 artifacts 结构，但缺少把每个阶段做扎实的方法能力。  
只用 SuperPowers，可以得到很强的执行能力，但缺少统一的 change 主线、artifact 归属和阶段 gate。

更有效的组合方式是：

- OpenSpec 提供治理骨架
- SuperPowers 提供执行能力
- 我们这套体系把两者装配成统一体验

前者解决“怎么管这件事”，后者解决“怎么把这件事做好”。

#### 3.2 两套体系必须融合，不能并排运行

如果只是把两套体系都装进项目里，而不做融合，结果通常不是能力叠加，而是两套流程同时在发号施令。

最常见的问题就是三件事：

- 争夺主动权：用户分不清下一步该听哪边的
- 各写各的文档：`proposal/design/tasks/spec` 和计划、review、验证记录分散在不同体系里
- 各走各的流程：状态不同步，文档归属不清，历史难以追踪

所以真正有效的做法不是“两个都要就行”，而是：

> 两个都要，但必须融合，而且必须有主从关系。

## 三、项目级文档能力

### 3.1 外置记忆
生成给 AI 看的外置记忆文档，并集合 openspec 同步更新，怎么实现的？

### 3.2 给人看的文档

1. 与 openspec 结合，生成当前变更的黑盒测试文档
2. 与 openspec 结合，生成本次提案涉及到的 API 接口变更，出现兼容性问题给于警告
3. 归档时自动将 API 文档与全局文档整合

第二类能力，是把 change 的验收标准提前显式化，而不是等代码写完再靠人临时想怎么验。

当前这类能力落在：

- `openspec/changes/<change>/blackbox-test.md`

它关注的是从外部可观察的行为，而不是内部实现细节。它的价值在于：

- 让评审者快速知道“这次到底应该怎么验收”
- 让开发、测试、评审在同一个黑盒标准上对齐
- 让 change 的交付标准成为正式产物，而不是散落在聊天记录里

这解决的是“做完了怎么验”的问题，而且这个问题必须跟 change 绑在一起，不能只留在一次临时对话里。

### 3.3 API 文档与沉淀能力

第三类能力，是把 API 变化从“代码里发生了变化”提升为“有 change 级说明，也有项目级沉淀”。

当前这部分能力分成两层：

- `openspec/changes/<change>/api-doc.md`
- `docs/reference/api.md`

前者描述这次 change 的 API 改了什么，后者沉淀项目级稳定 API 参考。

这类能力的价值在于：

- change 期间，接口消费者能快速看到“这次改了什么”
- change 归档前，API 变化不会只停留在一次变更里，而会同步到稳定文档
- API 文档不再只是“代码旁边顺手写一点”，而是正式交付的一部分

这解决的是“接口变化如何对外说明、如何长期沉淀”的问题。

### 这三类能力放在一起，形成的是一个闭环

- 项目级文档能力，负责提供上下文和项目地图
- change 级黑盒测试能力，负责提供验收标准
- API 文档能力，负责提供接口变化说明和长期沉淀

这三类能力都不是附加装饰，而是这套协作方式真正开始落地后的可见结果。

## 四、使用案例

如果只讲 OpenSpec 和 SuperPowers，而不讲 `SDD` 和 `TDD`，这套体系会显得只剩“流程”和“能力名词”，缺少真正落地的执行方法。

### SDD 解决的是复杂任务怎么稳定推进

这里的 `SDD`，核心指的是 `subagent-driven-development` 这类执行方式。

它的重点不是“多开几个 agent”本身，而是把实现过程拆成更受控的链路：

- 先有计划，再执行
- 每条任务可以由独立上下文完成，减少互相污染
- 实现之后先看是否符合 spec，再看代码质量
- 复杂任务可以并行推进，但最终仍然归属于同一个 change

它解决的是“任务多、上下文大、多人/多 agent 协作时，怎么把实现做稳”的问题。

### TDD 解决的是实现质量怎么被约束

`TDD` 在这套体系里不是可选装饰，而是很多代码任务的基本约束。

它强调的是：

- 先写失败测试
- 确认失败原因正确
- 再写最小实现让测试通过
- 最后再重构

它解决的是“实现是不是在按行为边界推进，而不是凭感觉堆代码”的问题。

### 两者和 OpenSpec 的关系

- OpenSpec 决定 change 现在处于 propose、apply 还是 archive
- `SDD` 决定 apply 阶段复杂任务如何拆分和协作
- `TDD` 决定 apply 阶段具体代码如何实现和收敛

所以真正的关系不是：

- OpenSpec 在管流程
- SuperPowers 在补充技巧

而是：

- OpenSpec 给出 change 主线
- SuperPowers 用 `planning / SDD / TDD / debugging / review / verification` 把主线内部的执行做实

## 五、4 阶段是更适合团队协作的默认形态

我们最后选择的对外主流程是：

```text
explore -> propose -> apply -> archive
```

原因很简单：

### 1. 4 阶段已经覆盖了完整生命周期

对于大多数 change，这 4 步已经足够：

- `explore`：把问题和边界想清楚
- `propose`：把方案和任务固化下来
- `apply`：实现、调试、测试、验证
- `archive`：收口、归档、沉淀

### 2. 4 阶段更容易被记住，也更容易教

从用户理解的角度，4 阶段天然更容易记住：

- 先想清楚
- 再定方案
- 再做实现
- 最后收口

这已经很自然了。

如果默认直接暴露 expanded / 6 阶段，用户就要额外理解：

- `new / continue / ff`
- `verify`
- `sync`

这会把产品层体验讲复杂。

### 3. 4 阶段不等于能力变少

这是最需要强调的一句：

> 4 阶段只是把复杂性藏到阶段内部，不是把能力做弱了。

也就是说：

- `propose` 内部仍然可以做 brainstorming、planning、artifact generation
- `apply` 内部仍然可以做 debugging、TDD、review、verification
- `archive` 内部仍然可以做 final checks 和文档刷新

我们选择 4 阶段，不是因为做不到更细，而是因为这是更适合团队协作和用户理解的默认产品形态。

## 六、这套方法在当前项目里的落地方式

如果结合当前项目来看，可以这样理解：

### 在 `explore` 阶段，我们通常在做什么

先判断这次问题属于哪一类：

- CLI orchestration
- agent projection
- OpenSpec overlay
- 项目规则本身

同时判断它是：

- 一个局部修复
- 还是一个跨模块 change

这时候融入的是：

- `brainstorming`
- 影响面分析
- codemap 阅读

### 在 `propose` 阶段，我们通常在做什么

把 change 固化到 `openspec/changes/<change>/` 下，明确：

- change target
- 方案边界
- 受影响目录
- tasks
- 需要不要改 spec

这时候融入的是：

- `writing-plans`
- artifact generation
- option comparison

### 在 `apply` 阶段，我们通常在做什么

在 change contract 约束下修改：

- `src/core/`
- `src/projection/`
- `assets/`
- `docs/`

同时把：

- `subagent-driven-development`
- `test-driven-development`
- `systematic-debugging`
- `requesting-code-review`
- `verification-before-completion`

这些能力嵌进实现过程，而不是等做完再补。

### 在 `archive` 阶段，我们通常在做什么

把这个 change 的结果真正收口：

- 验证结果是否真实
- 文档是否同步
- 这个 change 是否适合归档
- 后续人能不能看懂它为什么这么做

这时候融入的是：

- final checks
- docs refresh
- readiness checks

## 七、这套体系的核心价值

可以这样概括：

> 当 agent 已经很强之后，团队真正缺的不是更多能力，而是一条统一主线。  
> OpenSpec 给我们主线，SuperPowers 给我们方法，这套体系做的，是把两者融合成一套真正适合团队协作的默认工作流。

如果再进一步强调，可以补一句：

> 我们不是在工具上做加法，而是在协作上做收敛。

## 八、用户最值得带走的三点

如果最后只保留三点，最重要的是：

1. AI 开发真正难的，不只是“能不能做”，而是“做完之后团队怎么接得住”。
2. OpenSpec 和 SuperPowers 不是替代关系，一个管治理，一个管执行，二者缺一不可。
3. 这套体系的价值，不是把两套能力放在一起，而是把它们融合成一条统一主线，避免争夺主动权、重复写文档、各走各的流程。

这三点记住了，这套体系的价值也就讲明白了。
