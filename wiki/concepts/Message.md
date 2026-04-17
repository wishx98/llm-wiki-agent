---
title: "Message"
type: concept
tags: [a2a, core-primitive]
sources: [overview-a2a-protocol]
last_updated: 2026-04-17
---

## What It Is
Message 是 A2A 协议中客户端与远程代理之间的通信回合（communication turn）。每条 Message 具有一个 `role`（"user" 或 "agent"）并包含一个或多个 `Part`，用于承载文本、文件引用或结构化数据。

## Why It Matters
- Message 是 Task 推进的载体：客户端通过 Send Message 操作发起或继续 Task
- 支持多模态内容：通过 Part 机制，Message 可混合文本、文件、表单等多种内容类型
- 状态无关：Message 本身不携带 Task 状态，状态由独立的 Task 对象管理

## Key Fields / Mechanisms
- `role`：发送者角色，枚举值为 `ROLE_USER` 或 `ROLE_AGENT`
- `parts`：内容单元数组，每个元素为 `Part`
- `metadata`：扩展键值对
- `extensions`：消息级别的扩展声明

## Differences / Boundaries
- Message vs Task：Message 是单次通信，Task 是完整工作单元
- Message vs Part：Part 是 Message 的内容原子，Message 是 Part 的容器
- Message vs Artifact：Artifact 是代理生成的正式输出，结构上也是 Part 的集合，但语义上属于 Task 的产物而非通信回合

## Connections
- [[Task]] — Message 驱动 Task 的创建与状态转换
- [[Part]] — Message 的内容由 Part 组成
- [[AgentCard]] — Agent Card 中声明的 `acceptedInputModes` 限制 Message 中 Part 的媒体类型

## Open Questions
- Message 的 `extensions` 字段与 Artifact 的 `extensions` 字段在语义上是否有明确的互操作边界？
- 超大型 Message（含大量文件引用）是否会导致特定绑定（如 gRPC）的消息大小限制问题？
