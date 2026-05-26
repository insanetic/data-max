# data-max

A [Claude Code](https://claude.com/claude-code) **plugin** for **working with data end to end** — packaged as a one-plugin [marketplace](https://code.claude.com/docs/en/plugin-marketplaces) so it installs the same way everywhere.

Three [Agent Skills](https://code.claude.com/docs/en/skills) cover the lifecycle of a messy data file:

- **data-review** — cleanse and pare down: inspect a raw export and produce a tiered report on how to clean it for a warehouse.
- **data-transform** — execute that review: turn the file into clean, warehouse-ready table(s) via a rerunnable script.
- **metric-creator** — build DSL-compatible metric (data cube) and dimension definitions on top of clean data.

```bash
# In Claude Code:
/plugin marketplace add insanetic/data-max
/plugin install data-max@data-max
```

---

## Why a skill (and a plugin)?

An **Agent Skill** is a folder with a `SKILL.md` file. Its frontmatter `description` tells Claude *when* to use it; its body tells Claude *how*. The skill loads only when the task matches, and pulls in supporting `references/` only when needed — **progressive disclosure** that keeps context lean while carrying deep, opinionated knowledge. Packaging skills as a **plugin** in a **marketplace** lets you version and distribute them: across your machines, to a team, or to the public.

---

## Install

**Claude Code** (the marketplace — recommended):

```bash
/plugin marketplace add insanetic/data-max     # from GitHub
/plugin install data-max@data-max
# or, from a local clone:
/plugin marketplace add ./path/to/data-max
```

Update later with `/plugin marketplace update`; enable/disable via `/plugin`.

**Other agents (portability).** The Agent Skills format is an open spec, so the three folders under `skills/` work outside Claude Code too — they're plain `SKILL.md` directories with no Claude-Code-only syntax. Point your agent at them by copying or symlinking the folder into its skills directory:

| Agent | Skills directory |
|-------|------------------|
| Codex CLI | `~/.codex/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| GitHub Copilot CLI | `~/.copilot/skills/` |
| Cursor | project `.cursor/rules/` (as rules) |

```bash
# example: make data-review available to Codex
ln -s "$(pwd)/skills/data-review" ~/.codex/skills/data-review
```

Tool names in the skill bodies (Read, Grep, Bash…) follow Claude Code conventions; non-Claude agents map them to their own equivalents.

---

## The skills

| Skill | Invoke | Size¹ | What it does |
|---|---|---|---|
| **data-review** | `/data-max:data-review` | 3,226 | Reviews a data file (CSV/TSV/JSON/XML/Excel) for how cleanly it will land in a warehouse (BigQuery/Snowflake/ClickHouse/Postgres) and produces a tiered cleansing report, explaining every recommendation. *Reviews only — doesn't touch the data.* |
| **data-transform** | `/data-max:data-transform` | 1,653 | Consumes that review and produces the cleaned, warehouse-ready CSV(s) — including splitting one file into several by grain — via a rerunnable script under `tools/`. Requires a review first. |
| **metric-creator** | `/data-max:metric-creator` | 4,937 | Authors declarative, DSL-compatible metric (data cube) and dimension definitions as versioned, copy-pasteable JSON, driven by a DDL schema you provide. Produces `<source>/<metric>.vX.Y.json` files and a `dimensions.md`. |

¹ Tokens the `SKILL.md` body adds **when the skill activates** (not at rest — only the one-line description is always loaded); `references/` load on demand on top of this. Measured with [tiktoken](https://github.com/openai/tiktoken) (`o200k_base`) as a portable proxy — Claude's own tokenizer differs slightly.

**data-review → data-transform is a deliberate two-step pipeline:** the review produces the spec (the `<filename>-review.md` report) that the transform consumes. They are not interchangeable. **metric-creator** stands on its own — point it at a clean schema once the data is loaded. All three emit **artifacts** (reports, scripts, JSON/Markdown definitions) and deliberately refuse to write application code.

---

## Repository layout

```text
.
├── .claude-plugin/
│   ├── marketplace.json          # marketplace manifest (lists the data-max plugin)
│   └── plugin.json               # data-max plugin manifest
└── skills/
    ├── data-review/SKILL.md      # + references/
    ├── data-transform/SKILL.md   # + references/
    └── metric-creator/SKILL.md   # + references/
```

Skills are **auto-discovered** from `skills/` — adding a skill needs no manifest edit.

---

## License

[MIT](LICENSE).
