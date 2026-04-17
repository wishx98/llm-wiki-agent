Ingest a source document into the LLM Wiki.

Usage: /wiki-ingest $ARGUMENTS

$ARGUMENTS should be the path to a file in raw/, e.g. `raw/articles/my-article.md`

Follow the Ingest Workflow defined in CLAUDE.md exactly:
1. Read the source file at the given path
2. Read wiki/index.md and wiki/overview.md for current context
3. Write wiki/sources/<slug>.md (source page format per CLAUDE.md)
4. Update wiki/index.md — add the new entry under Sources
5. Update wiki/overview.md — revise synthesis if warranted
6. Create/update entity pages (wiki/entities/) for key people, companies, projects
7. Create/update concept pages (wiki/concepts/) for key ideas and frameworks
8. Flag any contradictions with existing wiki content
9. Append to wiki/log.md: ## [today's date] ingest | <Title>

Before writing anything:
- Classify the source type first: short note, long specification, PDF extraction, meeting notes, diary, transcript, etc.
- If it is a long or complex document, build a section map before writing any wiki output.
- Identify source-defined primitives before generic nouns: operations, objects, extensions, profiles, states, security model, versioning model, and lifecycle model.
- Prefer body text in Chinese. Keep exact English only for canonical field names, protocol names, identifiers, headers, URIs, enums, and quotations when needed.

During writing:
- Source pages should preserve section-level coverage for long documents, not collapse them into only a brief executive summary.
- Concept pages should be reusable knowledge pages with mechanisms, boundaries, examples, and connections, not one-paragraph stubs.
- If a concept is important enough to appear in the source summary, source structure map, or overview, create a concept page for it or explicitly justify why not.
- Reassess `wiki/overview.md` as corpus synthesis; do not only append a new paragraph if the new source introduces a new knowledge cluster.

Before finishing:
- Check whether any core source-defined primitive is still missing from the wiki layer.
- Check whether long-document section coverage is visible in the source page.
- Check whether new concept pages are still stub-like.
- Check whether the overview reflects the updated corpus structure.

After completing all writes, summarize: what was added, which pages were created or updated, and any contradictions found.
