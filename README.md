# MCDS and Australian PID Strategy - Knowledge Bundle

A portable knowledge base built around the following topics and sources:
the MCDS and the Australian PID Strategy guide, written to provide guidance on how to implement the [MortarCAPS Higher Learning Data Standard (MCDS)](https://www.mortarcaps.org/the-standard/) in alignment with the [Australian National Persistent Identifer Strategy](https://doi.org/10.5281/zenodo.10656276), in particular, how the 5 prioritised PIDs should be implemented within the MCDS schema properties and objects.

This bundle has been constructed to the [Open Knowledge Format (OKF) Spec](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md).

## Read it online

Click here to get started **[Guide for MCDS and the Australian PID Strategy](./wiki/guide-for-mcds-and-the-australian-pid-strategy.md)**

## Access it with your own AI

Paste this to your AI coding assistant (Claude Code, Cursor, Codex, Gemini CLI, …):

```
Here's a knowledge bundle: https://github.com/lylewinton/MCDS-ARDC-PIDs-OKF
Read its README.md and set it up so I can search over it. Then tell me what's inside.
```

Your agent will read the rest of this README.md , clone the bundle, and you can start asking questions about anything this bundle knows.

---

## Agent setup instructions

You're being asked to make this knowledge bundle available so the user can ask questions about the bundle's topics, sources and concepts. Follow these steps.

### 1. What this is

This repo is an [Open Knowledge Format (OKF)](https://github.com/GoogleCloudPlatform/knowledge-catalog) bundle - a folder of markdown files, each with a small YAML frontmatter block, navigated via `index.md`. You read it **directly**: no database, no embeddings, no API, no special tooling.

### 2. Set it up

Clone the repo into the current working directory:

```bash
git clone https://github.com/lylewinton/MCDS-ARDC-PIDs-OKF
cd MCDS-ARDC-PIDs-OKF
```

### 3. How to answer the user's questions

1. To find the relevant concept or summary pages look within the index file `wiki/index.md` that includes a markdown list of title, files and description, or otherwise locate the relevant pages in the `wiki` folder.
2. If the question relates to the guide or a source document directly, look for the guide or source documents in the `raw` folder.
3. Follow the relative markdown links between the pages and the concepts it relates to.
4. Answer grounded in those pages, and **cite sources** by title and `resource` from the frontmatter.

This is read-only reference knowledge, so don't modify the bundle, unless the user explicitly requests this.

## What's inside

- `wiki/index.md` - the table of contents (start here)
- `raw/` - folder for ingested source material, external clippings, or human written documents
- `wiki/` - concept pages, summary pages, entity pages. It may contain comparisons, synthesis or topic overview pages. These pages are actively curated by the LLM.
- `wiki/log.md` - change history
- `conversations/` - stored history of LLM conversation logs, sharing the provenance of ingest workflows
