---
title: "3GPP"
type: entity
tags: [organization, telecom, standards, 3GPP]
sources: [ig1453-agent-to-agent-protocol-for-telecoms-a2at-v2-0-0]
last_updated: 2026-04-16
---

## What It Is
3GPP（3rd Generation Partnership Project，第三代合作伙伴计划）是一个由全球多个电信标准组织协会组成的合作项目，成立于 1998 年 12 月。它制定的协议和技术规范构成了全球移动通信系统（包括 3G、4G LTE、5G 及未来 6G）的基础标准。

## Relevance to Wiki
- 3GPP TS 28.312 是 A2A-T 兼容的结构化意图数据模型来源之一，定义了通用 Intent、IntentExpectation 以及场景特定的期望模型（如 RadioNetworkExpectation、RadioServiceExpectation）。
- A2A-T 的 [[Task-T]] 和 [[Event-T]] 都支持 3GPP Intent 模式，通过引用 3GPP R19 的 YAML schema 实现结构化任务交互。
- A2A-T 文档指出，为达到 AN L4，行业已定义了一系列标准化接口，3GPP TS 28.312 是其中的关键组成部分。

## Key Connections
- [[A2A-T]] — 兼容 3GPP TS 28.312 意图接口的电信领域 A2A 扩展协议
- [[Task-T]] — 支持 3GPP Intent 模式的任务扩展 Profile
- [[Event-T]] — 支持 3GPP Intent 模式的事件订阅 Profile
- [[AutonomousNetworksL4]] — 3GPP 意图接口是实现 AN L4 的关键技术标准
