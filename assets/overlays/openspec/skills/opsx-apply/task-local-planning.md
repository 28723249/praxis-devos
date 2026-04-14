# 任务级微计划契约 (Task-Local Planning Contract)

仅在当前 OpenSpec task 过粗、无法安全直接执行时使用。
这是 `opsx-apply` 的内嵌微计划：不新开 workflow，不写 `docs/superpowers/...`，默认不落持久 artifact。

## 概览

写一个简短但可执行的内部 micro-plan，至少说明：

- Task intent
- Touched files
- Execution steps
- Verification checkpoints
- Parallel notes

## Scope Check

- 如果当前 task 混进了多个彼此无关的子系统，不要硬拆内部计划，先把问题退回 OpenSpec artifacts。
- 如果 task 目标一致但范围太大，就在这里细化。
- 如果 task 已经足够小且路径清楚，直接执行，不必强行写 micro-plan。

## 先看文件边界 (File Structure First)

- 列精确路径，区分 create、modify、verify。
- 跟随现有代码边界，不借机重构。
- 如果一步会横跨太多无关文件，先重审 task 边界。

## 步骤粒度 (Bite-Sized Step Granularity)

- 每一步只做一件事，能直接执行。
- 如果一个步骤里出现多个动词或多个结果，就继续拆。

## 输出模板

micro-plan 只放在当前工作上下文里：

```text
Task intent
- <what this OpenSpec task must accomplish before it can be checked off>

Touched files
- Modify: <exact/path>
- Create: <exact/path>
- Verify: <exact/path or command target>

Execution steps
1. <small concrete step>
2. <small concrete step>
3. <small concrete step>

Verification checkpoints
- <targeted test / command / manual check>

Parallel notes
- Sequential: <steps that must remain ordered>
- Optional parallel: <only if there is a genuinely safe split>
```

## TDD 优先

代码变更若有可测试行为，优先测试先行；纯配置、模板或文档改动不强制 TDD。

## 禁止占位符 (No Placeholders)

- 不要写 `TBD`、`TODO`、`implement later`、`fill in details`。
- 不要写 `add appropriate error handling`、`handle edge cases`、`write tests`、`update code as needed`。
- 不要只引用其他步骤而不写本步具体动作。

## Parallel Decision Rule

- 默认顺序执行。
- 只有在文件归属不重叠、协调成本低、没有隐藏顺序依赖时，才标记为可选并行。
- 拿不准就不要并行。

## Self-Review

- 步骤是否服务当前 task，而不是偷偷扩 scope？
- 文件路径和验证目标是否具体？
- 是否残留模糊步骤或占位语？
- 声称可并行的部分是否真的安全？

## 完成语义

- micro-steps 只是内部执行结构，不会变成正式 OpenSpec tasks。
- 所有必需 micro-step 完成且 verification passes 前，外层 OpenSpec task 保持未完成。
- 只要有必需 micro-step 阻塞或未完成，就不要勾选。
- 若执行中发现需求缺失、设计漂移或 artifact 错误，回到对应 OpenSpec artifact 处理。
