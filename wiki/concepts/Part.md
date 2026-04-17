---
title: "Part"
type: concept
tags: [a2a, core-primitive]
sources: [overview-a2a-protocol]
last_updated: 2026-04-17
---

## What It Is
Part 是 A2A 协议中最小的内容单元，存在于 Message 或 Artifact 之中。一个 Part 只能包含以下四种内容类型之一：文本（text）、原始二进制（raw）、文件 URL（url）或结构化数据（data）。

## Why It Matters
- Part 机制使 A2A 能够统一处理多模态内容，无需为每种媒体类型定义独立的消息格式
- 通过文件引用（URL）而非内联大数据，降低消息负载并支持大文件传输
- 结构化数据（data）Part 支持表单、JSON 等机器可读内容的交换

## Key Fields / Mechanisms
Part 为单选联合体（OneOf），必须且只能包含以下字段之一：
- `text`：纯文本字符串
- `raw`：原始二进制数据，可附带 MIME 类型
- `url`：外部资源引用（文件下载链接）
- `data`：结构化数据对象（如 JSON）

## Differences / Boundaries
- Part vs Message：Message 是通信容器，Part 是内容原子
- Part vs Artifact：Artifact 是 Task 的输出产物，由 Part 组成；Part 本身不携带 Task 级元数据（如产物名称、索引）
- `url` Part 与直接 HTTP 下载的区别：`url` Part 是在 A2A 语义框架内的文件引用，代理可据此理解文件与当前 Task 的关系

## Connections
- [[Message]] — Message 由 Part 数组组成
- [[Task]] — Task 的产物 Artifact 同样由 Part 组成

## Open Questions
- `raw` Part 在流式传输场景下是否支持分片（chunking）？规范中未明确说明。
- 不同绑定对 `data` Part 中嵌套 JSON Schema 的验证责任归属（客户端 vs 服务端）是否有差异？
