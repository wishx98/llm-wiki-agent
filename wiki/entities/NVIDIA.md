---
title: "NVIDIA"
type: entity
tags: [company, ai-hardware, semiconductor]
sources: [zyj-gemini-groq-3-lpx]
last_updated: 2026-04-17
---

## What It Is
NVIDIA 是全球领先的 GPU 与 AI 计算基础设施公司，总部位于美国加利福尼亚州。其产品广泛应用于图形渲染、深度学习训练、高性能计算（HPC）以及生成式 AI 推理。

## Why It Matters
- 在对话来源中，NVIDIA 是 **Vera Rubin** 平台及 **Groq 3 LPX** 低延迟推理加速器的发布方。
- NVIDIA 代表了当前 LLM 推理中追求“通用高吞吐”的 GPU 路线，与 Groq 代表的“专用低延迟”LPU 路线形成异构互补。

## Key Products & Platforms
- **Vera Rubin NVL72**：面向训练与高吞吐推理的全能 GPU 平台，负责 Prefill 阶段与 Decode 中的 Attention 计算。
- **NVIDIA Groq 3 LPX**：与 Groq 合作推出的机架级 LPU 推理加速器，专门优化 Decode 阶段的 FFN 与 MoE 延迟。
- **NVIDIA Dynamo**：用于 AFD（Attention-FFN Disaggregation）异构推理任务编排的软件框架。

## Connections
- [[Groq]] — 合作伙伴，LPU 架构技术的提供者
- [[Groq3LPX]] — NVIDIA 发布的异构推理加速器产品
- [[HeterogeneousInference]] — NVIDIA 正在推进的异构推理架构理念
