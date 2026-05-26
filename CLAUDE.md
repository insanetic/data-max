# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is a **Claude Code plugin** for working with data, published as a single-plugin **marketplace** — not an application. There is no build step, no test runner, and no runtime. "Shipping" means: edit a `SKILL.md` (or its supporting files), keep the manifests valid, commit, and push. Installers pull the result via `/plugin marketplace add insanetic/data-max`, then `/plugin install data-max@data-max`.

The marketplace `name` (in `marketplace.json`) and the plugin `name` (in `plugin.json`) are **both `data-max`** — so `data-max@data-max` (`<plugin>@<marketplace>`) is correct, not a typo. Skills are invoked as `/data-max:<skill>` (`/<plugin>:<skill>`).

## Layout

```text
.claude-plugin/marketplace.json   ← the marketplace manifest; lists the one plugin (data-max)
.claude-plugin/plugin.json        ← the data-max plugin manifest
skills/<skill>/SKILL.md            ← the skill itself (auto-discovered, no path config needed)
skills/<skill>/references/         ← progressive-disclosure docs, loaded on demand
skills/<skill>/scripts/            ← executable helpers a skill may run (none yet)
```

One plugin (`data-max`) ships three skills that form a data lifecycle:

- **`data-review`** — reviews a raw data file (CSV/TSV/JSON/XML/Excel) for warehouse readiness and produces a tiered cleansing report. Reviews only; never touches the data.
- **`data-transform`** — consumes a `data-review` report and produces the cleaned, warehouse-ready CSV(s) via a rerunnable script under `tools/`. **`data-review` → `data-transform` is a deliberate two-step pipeline** (the report is the spec), not interchangeable.
- **`metric-creator`** — authors versioned, DSL-compatible metric (data cube) and dimension definitions as copy-pasteable JSON, driven by a DDL schema the user provides. Stands on its own.

The skill `name` is also what users type after `/data-max:` — e.g. `/data-max:data-review`. The `data-` prefix on the pair is deliberate: it keeps them in the same "data file / data model" context and avoids a bare `review` (which could read as reviewing a metric).

## How skills are structured (the contract that matters)

A skill is a directory whose `SKILL.md` has YAML frontmatter. The two fields that do the work:

- **`name`** — MUST equal the skill's directory name, or the skill won't resolve; it's also the `/data-max:<name>` invocation token. When renaming, change the directory, the `name:`, **and every cross-reference to it** (the `data-review` and `data-transform` skills reference each other by name in their bodies and descriptions) in the same breath.
- **`description`** — this is the *only* thing Claude sees when deciding whether to auto-invoke the skill. It must pack both **what the skill does** and **the trigger phrases/situations** that should fire it. The strong descriptions here front-load concrete user utterances ("clean this export", "get this ready for the warehouse"). Treat the description as a retrieval target, not a summary.

`SKILL.md` body stays lean; depth lives in `references/*.md` and is pulled in only when needed (progressive disclosure). Skills emit **artifacts** (markdown reports, generated scripts under `tools/`, JSON/Markdown definitions) and explicitly refuse to write application code. Preserve that boundary when editing.

Frontmatter convention (keep all three skills consistent): `name`, `description`, then `user-invocable: true`, `license: MIT`, and a `metadata:` block carrying `author` and `version`. Don't revert to top-level `author`/`version`.
