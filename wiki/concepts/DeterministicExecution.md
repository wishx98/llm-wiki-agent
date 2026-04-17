---
title: "Deterministic Execution"
type: concept
tags: [llm-inference, hardware, scheduling]
sources: [zyj-gemini-groq-3-lpx]
last_updated: 2026-04-17
---

## What It Is
**Deterministic Execution（确定性执行）** 是一种由编译器预先编排计算、数据移动和同步时序的处理器调度策略。与传统的依赖硬件启发式缓存（如 CPU/GPU 的乱序执行、缓存未命中推测）不同，确定性执行在运行前就已确定每条指令的精确执行路径和时钟周期，从而彻底消除运行时的抖动（Jitter）。

## Why It Matters
- 在 LLM 推理的 **Decoding** 阶段，尾部延迟（Tail Latency）对用户体验至关重要，尤其是在 Agentic AI 的实时交互场景中。
- 传统 GPU 的缓存未命中、线程调度不确定性会导致同一请求的延迟在不同轮次波动，破坏“思维速度”的连贯性。
- Groq 的 LPU 通过确定性执行，保证每一轮 token 生成的时间都可预测，实现极低的且稳定的延迟。

## How It Works
1. **编译时编排**：编译器分析整个模型的数据依赖图，精确规划每一步计算、内存访问和芯片间通信的时序。
2. **运行时无猜测**：处理器不需要像 CPU/GPU 那样依赖分支预测、缓存替换策略或乱序执行来优化性能；它只需按照编译器生成的时间表“播放”即可。
3. **消除 Jitter**：因为没有运行时的不确定性，任何请求的延迟都收敛到同一个极窄的分布内，尾部延迟（P99/P99.9）与平均延迟几乎一致。

## Comparison with Traditional Processors

| 特性 | 传统 CPU/GPU | 确定性执行（LPU） |
| --- | --- | --- |
| **调度方式** | 运行时硬件启发式（乱序、推测） | 编译器预先编排 |
| **延迟可预测性** | 低（受缓存未命中、线程竞争影响） | 极高（每个周期的行为已知） |
| **Tail Latency** | 波动大 | 与平均延迟接近 |
| **灵活性** | 高（适合通用计算） | 低（针对特定模型深度优化） |

## Trade-offs
- **灵活性代价**：确定性执行需要为每个模型重新编译生成专属的调度表，不适合频繁更换模型或动态图结构。
- **适用边界**：最适合部署阶段模型固定、对延迟抖动极度敏感的生产环境（如实时 Agent、自动驾驶、高频交易）。

## Connections
- [[Groq3LPX]] — 采用确定性执行的核心产品
- [[Groq]] — 确定性执行技术的开创者
- [[LLMInferencePhases]] — Decoding 阶段是确定性执行发挥最大价值的地方
- [[AgenticAI]] — 目标应用场景对低 Jitter 有极高要求
