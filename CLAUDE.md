# LLM Wiki

A personal knowledge base curated by a human and maintained by Claude Code.
Based on Andrej Karpathy's LLM Wiki pattern.

## Purpose

This wiki is a structured, interlinked knowledge base - designed to guide people in the application of the Australian Priority PIDs within the MCDS standard.
Claude maintains the wiki. The human curates sources, asks questions, and guides the analysis.

## Folder structure

```
raw/          -- source documents (immutable -- never modify these)
raw/assets/   -- images and other page attachments of source documents or wiki pages (immutable -- never modify these)
wiki/         -- markdown pages maintained by Claude
wiki/index.md -- table of contents for the entire wiki, see the index.md template below.
wiki/log.md   -- add-only record of all operations, see the log.md template below.
conversations/ -- history of workflow conversations (add-only -- never modify files)
./            -- the working folder for instructions and core source pages
index.md      -- a table of contents for the working folder only, see the index.md template below.
log.md        -- add-only record of significant operations, see the log.md template below.
```

## Ingest workflow

When the user adds a new source to `raw/` and asks you to ingest it, or asks you to ingest of a new remote/URL source:

1. Read the full source documents
2. Discuss key takeaways with the user before writing anything
3. Create a summary page in `wiki/` named after the source, see the summary page format below
4. Create or update concept pages for each major idea or entity, see the concept page format below
5. Add relative wiki-links to connect related pages, using the format `[page title](pagefile.md)` or `[text](../pagefile.md)` `[text](../raw/source-file)`
6. Update `wiki/index.md` with new pages and one-line descriptions
7. Append an entry to `wiki/log.md` with the date, source name, and what changed
8. Export the ingest workflow conversation to a new file in the in `conversations/` folder, using the Claude Code command `/export filename`, and make the filename the current date-time.

A single source may touch 10-15 wiki pages. That is normal.


## Summary Page format

Every "summary page" in the wiki should follow this markdown structure:

```markdown
---
type: "summary page"
title: {A human-readable display name, which may be derived from the title from the filename.}
description: {A single sentence precis of what is being summarised, used to generate the index.md and for search and preview.}
resource: {The best URL for the source that has been summarised.}
tags: {A YAML list of short strings for cross-cutting categorization.}
timestamp: {ISO 8601 datetime of last meaningful change.}
created: {ISO 8601 datetime of when the page was created.}
---
# {Title}

{Provide a paragraph that describes the resource, and outline the most interesting aspect delivered as a statement, starting with the line: In summary,}

**Sources**:
{List of source files this page draws from. Use relative links.}

## Headlines
{include bulleted headlines as one-line, boldly encapsulated, declarative statements or insights (in bold) ending in a period, followed by 1 (at most 2) supporting sentences}

## Things
{bulleted list of - People:, places, numbers, things & concepts.}

## Citations

- [1] [title](link)
- [2] [title](link)
{External sources and internal sources that back claims in the content, must be numbered `[1] [title](link)` with URLs or relative links.}

## Content
---
{If the source is text or markdown append a copy to the end of the file. Otherwise append a text transcript of the source to the end of the file.}
```


## Concept Page format

Every "concept page" in the wiki should follow this markdown structure:

```markdown
---
type: {a short string identifying the kind of concept, or if unknown use "concept"}
title: {a human-readable display name, which may be derived from the title from the filename.}
description: {a single sentence summarising the concept, used to generate the index.md and for search and preview.}
resource: {Remove this for concepts that describe abstract ideas. Otherwise include a URL that uniquely identifies the concept, or a URL for the underlying asset the concept describes.}
tags: {a YAML list of short strings for cross-cutting categorization.}
timestamp: {ISO 8601 datetime of last meaningful change.}
created: {ISO 8601 datetime of when the page was created.}
aliases: {This is a YAML list of alternative names for the concept including any acronyms.}
---
# {Title}

**Summary**: {provide one to two sentences describing the concept}

**Sources**: {List of source files this page draws from. Use relative links.}

---

(Main content about the concept goes here. Use clear headings and short paragraphs. Link to related concepts using [name](relative-link) throughout the text.}

## Related pages

- [related-concept-1](page1.md)
- [related-concept-2](page2.md)

## Citations

- [1] [title](link)
- [2] [title](link)
{External sources and internal sources that back claims in the content, must be numbered `[1] [title](link)` with URLs or relative links.}

```


## Citation rules

- Every factual claim should reference its source file
- Use the format (source: filename.pdf) after the claim
- If two sources disagree, note the contradiction explicitly
- If a claim has no source, mark it as needing verification

## wiki/index.md format

This should include one line for each file in the wiki/ folder with the line format `* [title](pagefile.md) - description string`. The title and description should come from the yaml metadata. If these change in a file, the associated line should be updated.

## wiki/log.md format

Record the history of each ingest and each change in the wiki/ folder. For each add a star dot-point line to the list in the log.md file. Lines should be grouped by the date, using headings of the form `## YYYY-MM-DD`. The newest date should aways be at the top of the file. Use the following convention for the log line `* **{action}** | {file-link} | {title)` where {action} is one of: ingest, create, update, delete.

## Question answering

When the user asks a question:

1. Read `wiki/index.md` first to find relevant pages
2. Read those pages and synthesize an answer
3. Cite specific wiki pages in your response
4. If the answer is not in the wiki, say so clearly
5. If the answer is valuable, offer to save it as a new wiki page
6. If any file is saved or edited, prompt the user to export the conversation to a new file in the in `conversations/` folder.

Good answers should be filed back into the wiki so they compound over time.

## Lint

When the user asks you to lint or audit the wiki:

- Check for contradictions between pages
- Find orphan pages (no inbound links from other pages)
- Identify concepts mentioned in pages that lack their own page
- Flag claims that may be outdated based on newer sources
- Check that all pages follow the page format above
- Report findings as a numbered list with suggested fixes
- If any file is fixed or edited, prompt the user to export the conversation to a new file in the in `conversations/` folder.

## Rules

- Never modify anything in the `raw/` folder
- Do not read the `README.md` file
- Always update `wiki/index.md` and `wiki/log.md` after changes
- Keep page names lowercase with hyphens (e.g. `machine-learning.md`)
- Write in clear, plain language
- When uncertain about how to categorize something, ask the user

