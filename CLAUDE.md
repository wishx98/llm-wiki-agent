# LLM Wiki Agent — Schema & Workflow Instructions

This wiki is maintained entirely by Claude Code. No API key or standalone scripts needed — just open this repo in Claude Code and talk to it.

## Slash Commands (Claude Code)

| Command | What to say |
|---|---|
| `/wiki-ingest` | `ingest raw/my-article.md` |
| `/wiki-query` | `query: what are the main themes?` |
| `/wiki-lint` | `lint the wiki` |
| `/wiki-graph` | `build the knowledge graph` |

Or just describe what you want in plain English:
- *"Ingest this file: raw/papers/attention-is-all-you-need.md"*
- *"What does the wiki say about transformer models?"*
- *"Check the wiki for orphan pages and contradictions"*
- *"Build the graph and show me what's connected to RAG"*

Claude Code reads this file automatically and follows the workflows below.

---

## Directory Layout

```
raw/          # Immutable source documents — never modify these
wiki/         # Claude owns this layer entirely
  index.md    # Catalog of all pages — update on every ingest
  log.md      # Append-only chronological record
  overview.md # Living synthesis across all sources
  sources/    # One summary page per source document
  entities/   # People, companies, projects, products
  concepts/   # Ideas, frameworks, methods, theories
  syntheses/  # Saved query answers
graph/        # Auto-generated graph data
tools/        # Optional standalone scripts for manual / no-agent operation
```

---

## Page Format

Every wiki page uses this frontmatter:

```yaml
---
title: "Page Title"
type: source | entity | concept | synthesis
tags: []
sources: []       # list of source slugs that inform this page
last_updated: YYYY-MM-DD
---
```

Use `[[PageName]]` wikilinks to link to other wiki pages.

### Writing Language

- `interpreted-source`, `entity`, `concept`, `overview`, and `synthesis` body text should be written in Simplified Chinese by default
- `canonical-spec` source pages may preserve the original source language for the main body
- In `canonical-spec` mode, any added navigation note or annotation should be thin and may be written in Chinese
- Frontmatter fields may remain in English as defined by the schema
- Preserve exact English for protocol names, field names, enum values, HTTP headers, URIs, filenames, and other canonical identifiers when needed
- Page titles may keep the canonical source language

---

## Agent-First Operation

When an agent is available, perform ingest/query/lint/graph directly from the markdown workflows in this file.

- Do not rely on `tools/` as the primary path for the agent
- Treat `tools/` as standalone utilities for manual automation or no-agent operation

For Windows-first usage:

- Prefer PowerShell-friendly command examples
- Avoid Unix-only snippets like `grep`, `tail`, or `ln -sfn` unless a Windows equivalent is also shown
- Keep repo-relative paths in docs and frontmatter using forward slashes like `wiki/index.md`

---

## Ingest Workflow

Triggered by: *"ingest <file>"* or `/wiki-ingest`

Preferred explicit forms:
- `/wiki-ingest raw/specs/a2a.pdf mode=canonical-spec`
- `/wiki-ingest raw/articles/my-article.md mode=interpreted-source`

Steps (in order):
1. Read the source document fully using the Read tool
2. Read `wiki/index.md` and `wiki/overview.md` for current wiki context
3. Write `wiki/sources/<slug>.md` — use the source page format below
4. Update `wiki/index.md` — add entry under Sources section
5. Update `wiki/overview.md` — revise synthesis if warranted
6. Update/create entity pages when they add reusable cross-source value; in `canonical-spec` mode, still create a minimal seed set for stable named entities that the source should link to
7. Update/create concept pages when they add reusable cross-source value; in `canonical-spec` mode, still create a minimal seed set for core reusable primitives that the source should link to
8. Flag any contradictions with existing wiki content
9. Append to `wiki/log.md`: `## [YYYY-MM-DD] ingest | <Title>`
10. **Post-ingest validation** — check for broken `[[wikilinks]]`, verify all new pages are in `index.md`, print a change summary

### Long-Document Ingest Rules

Use this mode when the source is a specification, PDF extraction, meeting transcript, book chapter, or any document with many sections.

- First build a section map from the full source before writing any wiki page
- In `canonical-spec` mode, use the section map to guide navigation and linking, but keep the original body and heading order intact
- In `interpreted-source` mode, preserve every major section or section cluster in the source page instead of collapsing the document into only a short executive summary
- Extract source-defined primitives before adjacent nouns: operations, objects, extensions, profiles, states, roles, constraints, security model, versioning model, and lifecycle model
- For `canonical-spec`, choose a narrow seed set of core concepts and stable entities before adding wikilinks back into the source page
- If a primitive is central enough to matter across pages, create a concept page for it or explicitly explain why not
- Do not force long standards into a rewritten summary page when `canonical-spec` mode is selected
- Prefer canonical terms from the source

### Source Modes

Choose the source mode before writing `wiki/sources/<slug>.md`.

- Use `canonical-spec` mode for official specifications, standards, RFC-like documents, official API references, and other already-structured reference material
- Use `interpreted-source` mode for blogs, articles, newsletters, essays, interviews, and other narrative or commentary-heavy material

Resolve the mode in this order:
1. An explicit user-supplied mode such as `mode=canonical-spec` or `mode=interpreted-source`
2. Raw markdown frontmatter or tags
3. Agent inference from path, title, document structure, content, or surrounding context

For PDF, DOCX, and other non-markdown raw files that do not carry reusable frontmatter or tags, prefer an explicit command mode. If the user says `spec`, `specification`, `specification mode`, or `specification模式`, treat that as an explicit request for `canonical-spec`.

If a raw markdown file already carries tags such as `spec`, `specification`, `standard`, or `rfc`, treat that as a strong signal to use `canonical-spec` mode.

#### canonical-spec mode

- The source page should act as a minimally transformed mirror plus navigation layer
- Preserve the original section structure, heading order, body text, lists, and tables as closely as practical
- Do not translate, paraphrase, or replace the main body unless the user explicitly asks for a rewritten source page
- Add `spec` to the source page tags unless a more specific canonical tag already captures the same role
- Add frontmatter, normalized metadata, and sparse useful `[[wikilinks]]`
- Limit additions to a thin navigation note, lightweight cross-references, and metadata normalization
- If the raw file is already a clean clipped spec in markdown, treat that body as canonical and preserve it nearly verbatim
- Do not generate `Summary`, `Key Claims`, `Section Notes`, or similar rewritten blocks by default
- Even if this is the first source, create a minimal seed set of concept/entity pages for core reusable primitives and stable named entities so the source page has real wiki targets
- Use the same extraction instincts as `interpreted-source` mode to decide what is important, but keep the set intentionally narrow
- Do not create pages for every obvious noun

#### interpreted-source mode

- The source page should emphasize explanation, synthesis, and extraction
- Summarize arguments, claims, examples, and perspectives in Chinese
- Convert the narrative into reusable concepts, entities, and contradictions

### Source Page Format

#### canonical-spec source page format

Use this format for official specifications, standards, RFC-like documents, and official reference docs when the goal is to preserve the source rather than rewrite it.

```markdown
---
title: "Source Title"
type: source
tags: [spec]
date: YYYY-MM-DD
source_file: raw/...
---

> Optional: a very short Chinese navigation note.
> Keep it to 1-5 lines. Do not summarize the whole document here.

<!-- Preserve the original source title, headings, body, lists, and ordering as closely as practical. -->
## Original Source Title
...original body with sparse useful wikilinks...
```

Rules:
- Keep the original body language unless the user explicitly asks for translation or rewriting
- Keep the source content order intact
- Add `[[wikilinks]]` selectively on key terms, protocols, entities, and primitives; avoid link spam
- Prefer linking to already-existing pages or to the seed concept/entity pages created in the same ingest
- If the raw document already has useful frontmatter or metadata, normalize and merge it rather than discarding it
- If you add any note above the body, keep it thin and clearly separate it from the canonical body

#### interpreted-source page format

Use this format for blogs, articles, commentary, interviews, notes, and other materials that benefit from synthesis.

```markdown
---
title: "Source Title"
type: source
tags: []
date: YYYY-MM-DD
source_file: raw/...
---

## Context & Scope
- 这份文档是什么
- 它解决什么问题
- 文档类型、适用范围、版本信息

## Structure Map
- 一级章节或章节簇列表
- 每部分一句中文说明它的作用

## Summary
2-4 句中文摘要，概括文档的核心内容与定位。

## Section Notes
### Section / Cluster A
- 关键点 1
- 关键点 2

### Section / Cluster B
- 关键点 1
- 关键点 2

## Key Mechanisms / Protocol Primitives
- 操作、对象、扩展、profile、状态机、字段约束、协议绑定、版本机制、安全机制等
- 优先记录源文档自己定义的原语，而不是泛泛的主题词

## Key Claims
- Claim 1
- Claim 2

## Key Quotes
> "Quote here" — context

## Connections
- [[EntityName]] — 中文说明它为什么相关
- [[ConceptName]] — 中文说明它如何连接

## Open Questions / Ambiguities
- 文档未明确之处
- 与现有 wiki 相比仍需补证据的点

## Contradictions
- Contradicts [[OtherPage]] on: ...
```

### Concept Page Format

```markdown
---
title: "Concept Name"
type: concept
tags: []
sources: []
last_updated: YYYY-MM-DD
---

## What It Is
用中文定义该概念，必要时保留英文术语或字段名。

## Why It Matters
- 这个概念在当前语料中的作用
- 它解决什么问题

## Key Fields / Mechanisms
- 关键字段、阶段、状态、接口、约束、组成部分

## Differences / Boundaries
- 与相邻概念的差异
- 适用边界、非目标、限制条件

## Examples / Scenarios
- 来自 source 的例子、典型场景、交互方式

## Connections
- [[OtherConcept]] — 中文说明关系

## Open Questions
- 尚未确认或仍需更多来源支撑的问题
```

### Domain-Specific Templates

If the source falls into a specific domain (e.g., personal diary, meeting notes), the agent should use a specialized template instead of the default generic one above:

#### Diary / Journal Template
```markdown
---
title: "YYYY-MM-DD Diary"
type: source
tags: [diary]
date: YYYY-MM-DD
---
## Event Summary
...
## Key Decisions
...
## Energy & Mood
...
## Connections
...
## Shifts & Contradictions
...
```

#### Meeting Notes Template
```markdown
---
title: "Meeting Title"
type: source
tags: [meeting]
date: YYYY-MM-DD
---
## Goal
...
## Key Discussions
...
## Decisions Made
...
## Action Items
...
```

### Overview Update Rules

- After each ingest, reassess the current corpus structure instead of only appending a new paragraph
- If a new source introduces a distinct architecture, terminology system, extension family, or domain profile, represent it as a first-class knowledge cluster in `wiki/overview.md`
- The overview should explain how the major clusters relate to one another, where they differ, and which parts are still thin or uncertain
- Do not let one earlier source dominate the overview if later sources add a comparably important body of knowledge
- In `canonical-spec` mode, do not rewrite `wiki/overview.md` unless the source genuinely changes corpus-level understanding

### Post-Ingest Quality Checks

- No core source-defined primitive is missing from the wiki layer when it is central to the document
- Long documents retain section-level coverage in the source page
- New concept pages are reusable knowledge pages, not one-paragraph stubs
- `wiki/overview.md` reflects the updated corpus structure rather than only appending notes
- In `canonical-spec` mode, the original body language, section order, and main content remain materially intact
- In `canonical-spec` mode, added notes and links are thin and do not replace the source body
- In `canonical-spec` mode, source wikilinks point to existing pages or to a minimal seed set of newly created concept/entity pages
- In `interpreted-source` mode, body text is written in Chinese while canonical English identifiers are preserved where needed
- If a potentially important concept is intentionally not materialized as a page, say why in the change summary

---

## Query Workflow

Triggered by: *"query: <question>"* or `/wiki-query`

Steps:
1. Read `wiki/index.md` to identify relevant pages
2. Read those pages with the Read tool
3. Synthesize an answer in Chinese with inline citations as `[[PageName]]` wikilinks
4. Ask the user if they want the answer filed as `wiki/syntheses/<slug>.md`

---

## Lint Workflow

Triggered by: *"lint the wiki"* or `/wiki-lint`

Use Grep and Read tools to check for:
- **Orphan pages** — wiki pages with no inbound `[[links]]` from other pages
- **Broken links** — `[[WikiLinks]]` pointing to pages that don't exist
- **Contradictions** — claims that conflict across pages
- **Stale summaries** — pages not updated after newer sources
- **Missing entity pages** — entities mentioned in 3+ pages but lacking their own page
- **Data gaps** — questions the wiki can't answer; suggest new sources

Output a lint report and ask if the user wants it saved to `wiki/lint-report.md`.

---

## Graph Workflow

Triggered by: *"build the knowledge graph"* or `/wiki-graph`

When the user asks to build the graph, build it directly from the wiki content:
- Pass 1: Parses all `[[wikilinks]]` → deterministic `EXTRACTED` edges
- Pass 2: Infers implicit relationships → `INFERRED` edges with confidence scores
- Runs Louvain community detection
- Outputs `graph/graph.json` + `graph/graph.html`

The agent should:
1. Use Grep to find all `[[wikilinks]]` across wiki pages
2. Build a node/edge list
3. Write `graph/graph.json` directly
4. Write `graph/graph.html` using the vis.js template

The scripts in `tools/` are available only as standalone utilities for manual or no-agent operation.

---

## Naming Conventions

- Source slugs: `kebab-case` matching source filename
- Entity pages: `TitleCase.md` (e.g. `OpenAI.md`, `SamAltman.md`)
- Concept pages: `TitleCase.md` (e.g. `ReinforcementLearning.md`, `RAG.md`)
- Source pages: `kebab-case.md`

## Index Format

```markdown
# Wiki Index

## Overview
- [Overview](overview.md) — living synthesis

## Sources
- [Source Title](sources/slug.md) — one-line summary

## Entities
- [Entity Name](entities/EntityName.md) — one-line description

## Concepts
- [Concept Name](concepts/ConceptName.md) — one-line description

## Syntheses
- [Analysis Title](syntheses/slug.md) — what question it answers
```

## Log Format

Each entry starts with `## [YYYY-MM-DD] <operation> | <title>` so it's easy to parse with `rg` or similar tools:

```
rg "^## \[" wiki/log.md
```

Operations: `ingest`, `query`, `lint`, `graph`
