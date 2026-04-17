---
title: "Agentic AI"
type: concept
tags: [ai, agent, llm-inference]
sources: [zyj-gemini-groq-3-lpx]
last_updated: 2026-04-17
---

## What It Is
**Agentic AI（智能体 AI）** 是指能够自主感知环境、进行多步推理、调用工具并与其他智能体协作，以完成复杂目标的 AI 系统。它不再局限于“一问一答”的对话模式，而是具备持续行动、自我修正和闭环决策的能力。

## Why It Matters
- Agentic AI 对推理延迟提出了前所未有的要求：智能体需要以“思维速度”（Speed of Thought）进行内部模拟、链式思考（Chain of Thought）和多 Agent 协商。
- 这种需求直接推动了专用低延迟推理硬件（如 [[Groq3LPX|Groq 3 LPX]]）的发展，因为传统 GPU 在单用户高 TPS 场景下的能效极低。

## Key Characteristics
1. **自主决策**：能够根据环境反馈动态调整行动路径，而非仅依赖预设流程。
2. **多步推理（Chain of Thought）**：在给出最终答案前，会在后台进行大量内部 token 的推理和验证。
3. **工具使用（Tool Use）**：可以调用外部 API、数据库、搜索引擎或执行代码。
4. **多 Agent 协作**：多个专业化 Agent 可以并行工作、交换信息、共同解决复杂任务。
5. **实时闭环**：在具身智能（Embodied AI）、自动驾驶等场景中，感知-决策-行动的循环必须在毫秒级完成。

## TPS Requirements by Scenario
根据对话来源中的分析，Agentic AI 场景可按单用户 TPS 需求分为以下档位：

| TPS 分段 | 场景类型 | 典型应用 |
| --- | --- | --- |
| 100 - 150 | 流畅交互 | 高级编程助手（GitHub Copilot、Cursor） |
| 200 - 400 | 推理与验证 | 思维链推理（CoT）、自我修正、实时翻译 |
| 500 - 800 | 多智能体协作 | 自动软件工程（如 Devin）、多 Agent 策略分析 |
| 1000+ | 思维速度 | 实时世界模型仿真、高频自动驾驶决策、投机采样校验 |

## The Hardware Implication
- **100 TPS 分水岭**：100 TPS 以下是面向人类的“阅读速度”，系统可以通过增大 Batch Size 来优化能效；100 TPS 以上则是面向机器的“思考速度”，必须牺牲 Batch Size 和能效来换取低延迟。
- **异构推理需求**：Agentic AI 的普及使得“通用 GPU 包办一切”的模式难以为继，催生了 GPU + LPU 的 [[HeterogeneousInference|异构推理]] 架构。

## Connections
- [[Groq3LPX]] — 专为 Agentic AI 低延迟 Decode 设计的加速器
- [[HeterogeneousInference]] — 支撑 Agentic AI 的硬件架构演进方向
- [[SpeculativeDecoding]] — 提升 Agent 推理速度的关键算法技术
- [[VisionLanguageModel]] — 多模态 Agent 感知环境的核心模型
