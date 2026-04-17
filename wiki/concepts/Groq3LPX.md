---
title: "Groq 3 LPX"
type: concept
tags: [hardware, llm-inference, low-latency, agentic-ai]
sources: [zyj-gemini-groq-3-lpx]
last_updated: 2026-04-17
---

## What It Is
**NVIDIA Groq 3 LPX** 是 NVIDIA 针对 Vera Rubin 平台推出的机架级低延迟推理加速器，基于 [[Groq]] 的 LPU（Language Processing Unit）架构设计。它专为“智能体 AI”（Agentic AI）时代的极致低延迟 Decode 场景而生，通过与 GPU 的异构协作，解决大规模模型推理中的延迟与吞吐平衡问题。

## Why It Matters
- 传统 GPU 在 Decode 阶段（矩阵-向量乘法）受限于 HBM 内存带宽，单用户高 TPS 时效率极低。
- Groq 3 LPX 通过 **SRAM-First** 和 **确定性执行**，将 Batch Size = 1 的延迟推向物理极限，目标实现 **1000+ TPS** 的“思维速度”。
- 它标志着推理架构从“通用计算”向“专用异构”的演进。

## Key Specifications
- **规模**：机架级架构，由 256 个 Groq 3 LPU 互联组成。
- **算力**：315 PFLOPS AI 推理算力。
- **内存**：128 GB 片上 SRAM（On-chip SRAM）。
- **带宽**：机架级 SRAM 带宽 40 PB/s，扩展带宽 640 TB/s。
- **能效**：相比传统方案，每兆瓦推理吞吐量最高提升 **35 倍**。

## Core Architectural Innovations
1. **SRAM-First Architecture**：模型权重直接分散存储在芯片内部 500MB SRAM 中，与计算单元物理距离极短，消除了从 HBM 反复搬运权重的开销。
2. **Deterministic Execution**：采用编译器控制的调度，数据移动、计算和同步完全由软件预先编排，消除硬件缓存启发式带来的 Jitter 和尾部延迟。
3. **AFD (Attention-FFN Disaggregation)**：通过 NVIDIA Dynamo 软件编排，将推理任务拆解——GPU 负责 Attention 计算，LPU 负责 FFN/MoE 执行，两者通过高速互联交换中间激活值。

## Role in the Inference Pipeline
- **GPU（Vera Rubin NVL72）**：负责训练、高吞吐 Prefill、以及 Decode 中的 Attention 计算。
- **LPU（Groq 3 LPX）**：专门负责 Decode 阶段中对延迟极度敏感的 FFN 与 MoE 执行。
- 这种分工被比喻为：**大卡车（GPU）** 负责一次性把大批货物运到仓库（Prefill），而 **闪送摩托车（LPU）** 负责把包裹一件件极速送到家（Decoding）。

## Target Scenarios
- **Speed of Thought**：单用户 1000+ TPS，支撑智能体的实时自我博弈与链式思考（Chain of Thought）。
- **Multi-Agent Orchestration**：500-800 TPS，支撑多智能体协作的自动化闭环。
- **Real-time VLM & Embodied AI**：实时视频描述、自动驾驶决策、机器人控制（VLA）等低延迟多模态应用。

## Connections
- [[NVIDIA]] — 产品发布方
- [[Groq]] — LPU 架构技术合作方
- [[HeterogeneousInference]] — Groq 3 LPX 所处的异构推理架构范式
- [[LLMInferencePhases]] — Prefill 与 Decoding 阶段的分工背景
- [[AttentionFFNDisaggregation]] — AFD 任务拆解机制
- [[DeterministicExecution]] — 核心调度创新
- [[SRAMFirstArchitecture]] — 核心存储创新
- [[AgenticAI]] — 目标应用场景
