Ingest a source document into the LLM Wiki.

Usage: `/wiki-ingest <path> [mode=canonical-spec|interpreted-source]`

Examples:
- `/wiki-ingest raw/specs/a2a.pdf mode=canonical-spec`
- `/wiki-ingest raw/articles/my-article.md mode=interpreted-source`
- `/wiki-ingest raw/clippings/official-spec.md`

`mode=canonical-spec` is preferred for official specifications, standards, RFC-like documents, and official reference docs.
`mode=interpreted-source` is preferred for blogs, articles, essays, newsletters, and commentary-heavy material.

If the user says `spec`, `specification`, `specification mode`, or `specification模式`, treat that as an explicit request for `canonical-spec` mode.

Follow the Ingest Workflow defined in CLAUDE.md exactly:
1. Read the source file at the given path
2. Read wiki/index.md and wiki/overview.md for current context
3. Write wiki/sources/<slug>.md using the selected source mode
4. Update wiki/index.md and wiki/log.md
5. Update wiki/overview.md only when warranted by corpus-level change; update entity/concept pages when warranted, and in `canonical-spec` mode create a minimal seed set first so the source has wiki targets

Before writing anything:
- Classify the source type first: short note, long specification, PDF extraction, meeting notes, diary, transcript, etc.
- Choose a source mode first: `canonical-spec` for official structured references, or `interpreted-source` for blogs/articles/commentary.
- Resolve source mode in this order: explicit command argument, raw frontmatter/tags, then agent inference from structure/content.
- For PDF, DOCX, and other non-markdown raw files that do not carry reusable frontmatter/tags, prefer an explicit command mode such as `mode=canonical-spec`.
- If the raw markdown already has tags like `spec`, `specification`, `standard`, or `rfc`, treat that as a strong signal for `canonical-spec` mode.
- If it is a long or complex document, build a section map before writing any wiki output.
- Identify source-defined primitives before generic nouns: operations, objects, extensions, profiles, states, security model, versioning model, and lifecycle model.
- In `canonical-spec` mode, the goal is minimal transformation: preserve the source body and structure.
- In `canonical-spec` mode, choose a narrow seed set of core concepts and stable entities before adding wikilinks back into the source.
- In `interpreted-source` mode, the goal is synthesis: explain the material in Chinese.

During writing:
- In `canonical-spec` mode, keep the original body text, heading order, lists, and section flow substantially intact.
- In `canonical-spec` mode, do not replace the body with `Summary`, `Key Claims`, `Section Notes`, or other rewritten blocks unless the user explicitly asks for that.
- In `canonical-spec` mode, limit edits to frontmatter normalization, `spec` tagging, sparse useful `[[wikilinks]]`, and at most a very thin navigation note above the body.
- If the raw file is already a clean clipped spec in markdown, treat it as the canonical body and preserve it nearly verbatim.
- In `canonical-spec` mode, create a minimal seed set of concept/entity pages for the core reusable primitives and stable named entities, even if this is the first source.
- Use those seed pages as the primary wikilink targets in the source page.
- In `interpreted-source` mode, use the summary-style template from CLAUDE.md and write the body in Chinese.
- For both modes, avoid link spam. Link only key terms, entities, and reusable primitives.
- Only update overview/entities/concepts when the source adds reusable cross-document knowledge.

Before finishing:
- In `canonical-spec` mode, verify that the original body language, structure, and main content remain materially intact.
- In `canonical-spec` mode, verify that added notes and links are thin and do not replace the source body.
- In `canonical-spec` mode, verify that at least the core seed concepts/entities were created before linking the source page.
- In `interpreted-source` mode, verify that long-document coverage is visible and the body is written in Chinese.
- Check whether any core source-defined primitive is still missing from the wiki layer.
- Check whether any new concept pages are still stub-like.
- Check whether the overview really needed updating.

After completing all writes, summarize: what was added, which pages were created or updated, which mode was used, and any contradictions found.
