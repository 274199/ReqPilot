Status: Active
Owner: Backend/AI
Version: v1.0
Last Updated: 2026-03-01
Related Docs: doc/01-iterations/S01/S01-开发计划.md; doc/03-tech-specs/TS-0001-技术规范.md

# AI 任务卡（AI-TASK-S01-B3）

## 1. 任务目标

定义 LLMService 与 Agent 插件化实现方案，落地 Refiner 与 Finalizer 两类能力。

## 2. 输入上下文

- `doc/01.技术设计说明书.md`
- `doc/03-tech-specs/TS-0001-技术规范.md`

## 2.1 来源需求ID

- `RI-0001`
- `R-0001`

## 3. 约束条件

1. Prompt 必须独立文件管理。
2. 返回结构必须遵循统一 JSON。
3. 模型异常必须可重试并可观测。

## 4. AI 输出摘要

待执行阶段补充。

## 5. 人工复核

| Check Item | Result(Pass/Revise/Drop) | Reviewer | Notes |
|---|---|---|---|
| Agent 接口一致性 | Pending |  |  |
| Prompt 与输出结构一致性 | Pending |  |  |
| 错误处理与重试策略 | Pending |  |  |

## 6. 关联代码与文档

- 代码：待补充
- 文档：`doc/01-iterations/S01/S01-开发计划.md`
