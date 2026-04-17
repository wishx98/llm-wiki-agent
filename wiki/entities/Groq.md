---
title: "Groq"
type: entity
tags: [company, ai-hardware, semiconductor]
sources: [zyj-gemini-groq-3-lpx]
last_updated: 2026-04-17
---

## What It Is
Groq 是一家专注于低延迟 AI 推理芯片设计的美国公司，以其创新的 **LPU（Language Processing Unit）** 架构而闻名。Groq 的核心设计理念是通过编译器控制的确定性执行和片上 SRAM 存储，消除传统 GPU 中因 HBM 访存带来的延迟抖动。

## Why It Matters
- Groq 是 LPU 架构的先驱，其技术在单用户、低 Batch Size 的 Decode 场景中展现出远超传统 GPU 的 token 生成速度。
- 在对话来源中，Groq 与 [[NVIDIA]] 合作推出 **Groq 3 LPX**，将 LPU 的极速响应能力与 NVIDIA 的 GPU 生态相结合。

## Key Technologies
- **LPU（Language Processing Unit）**：专为 LLM 推理优化的处理器，权重常驻片上 SRAM，无需访问外部 HBM。
- **确定性执行（Deterministic Execution）**：编译器预先编排数据移动、计算和同步，彻底消除 Jitter。
- **Tensor Streaming Processor（TSP）**：Groq 早期的芯片架构，强调可预测的高吞吐低延迟执行。

## Connections
- [[NVIDIA]] — 合作伙伴，共同推出 Groq 3 LPX
- [[Groq3LPX]] — 基于 Groq LPU 技术构建的机架级推理加速器
- [[SRAMFirstArchitecture]] — Groq 架构的核心设计理念
- [[DeterministicExecution]] — Groq 区别于 GPU 的关键调度机制
