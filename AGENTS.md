# AGENTS.md

Working agreement for every AI agent (Cline, Codex, Cursor, Claude Code, Copilot) in this
repository. Read this before starting a task.

## Skills are installed — use them

Ten skills ship in this repo at `.agents/skills/`. Cline discovers that directory automatically at
session start, so their names and descriptions are visible with nothing to install. If you are an
agent that reads a different directory (for example `.claude/skills`), look for these skills there
or tell the user they need copying.

**Rule: before you start a task, check the skill catalog. If a skill's description matches the
task, load that skill and follow it.** Do not paraphrase a skill from memory or skip it because
the task "looks small".

| Skill | Load it when |
|---|---|
| `ponytail` | **Default for all coding work** — writing, fixing, refactoring, reviewing code, choosing dependencies. Smallest complete change. |
| `code-simplifier` | Code you just changed should be simplified: clarity, naming, nesting, redundant abstractions — behaviour unchanged. Run it after implementing, before review. |
| `grilling` | A plan, design or decision needs stress-testing through rounds of questions. |
| `grill-with-docs` | The user says "grill me" and the decisions must leave ADRs and a glossary behind. Runs `grilling` + `domain-modeling`. |
| `domain-modeling` | Project terminology, `GLOSSARY.md`, or ADRs in `docs/adr/` are being created or changed. |
| `skill-creator` | A new skill is being created or an existing one edited — including its `description`, scripts and validation. |
| `archify` | A diagram is wanted (architecture, workflow, sequence, dataflow, lifecycle, ERD, class, tree, timeline, waterfall) or an answer as a one-page HTML explainer. |
| `graphify` | A question about the codebase, its architecture or file relationships — treat it as a knowledge-graph query first, especially when `graphify-out/` exists. |
| `ui-ux-pro-max` | Designing, building, reviewing or fixing interfaces: pages, components, design systems, accessibility, layout, typography, colour, charts, stack-specific UI. |
| `web-design-guidelines` | A UI review or accessibility/UX audit is requested — checks files against the Web Interface Guidelines. |

### How to load a skill

* **Cline:** invoke the `skills` tool with the skill name, or type `/skill-name` in chat.
* **Other agents:** call their equivalent skill/command tool with the skill name.

Vendored skills say "call the Skill tool" — that means the tool listed above. It is the same
tool under a different name per agent.

`grill-with-docs` intentionally calls other skills. Run the chain
(`grill-with-docs` → `grilling` + `domain-modeling`) instead of inlining the interview yourself.

## Default working loop

1. **Understand** — read the code the task touches. If the request is ambiguous or the design is
   risky, run `grilling` (or `grill-with-docs` when the outcome should be documented) and wait for
   answers before writing code.
2. **Plan** — list the files, callers, tests and config the change must reach.
3. **Implement** — under `ponytail`: the smallest complete change, matching the conventions
   already in this repo. No unrequested abstractions, options or dependencies.
4. **Simplify** — run `code-simplifier` over the code you touched: same behaviour, less to read.
5. **Check** — run the build/tests/linters that exist here. Ponytail's rule still applies: new
   non-trivial logic gets one small test or self-check.
6. **Explain** — call `archify` when a diagram or shareable page genuinely helps. Skip it for
   prose-sized answers. For UI work, pass the result through `web-design-guidelines`.

Never skip steps the user asked for to keep a diff small. "Lazy" means less code, not less care.

## Repo conventions

* Skills are vendored, unmodified copies. **Do not edit files under `.agents/skills/`** — put
  project-specific guidance in this file, or add a new skill of your own.
* Generated artifacts belong out of the tree: `archify` writes to `.archify/` (git-ignored).
* Diagram/explainer output is a build artifact of the conversation, not source. Commit only what
  the user asks to keep.
* Prerequisites differ per skill: Node.js 18+ for `archify`; Python 3 for `ui-ux-pro-max` and the
  `skill-creator` scripts; `graphify` bootstraps its own CLI with `uv tool install graphifyy`. The
  rest is plain Markdown.
* Where a vendored skill says `CLAUDE.md`, it means this file.
* On Windows, run skill Python scripts with `PYTHONUTF8=1`; `skill-creator`'s validator otherwise
  fails on UTF-8 content.
* On Windows, `archify` may fail at output publication with `output/target-changed`. That is a known
  upstream guard issue, not a broken install: report it once and offer the WSL or newer-release
  workaround instead of retrying the same command in a loop.

## Project specifics

Add stack, commands, and business rules for this repository below. Keep it short and factual.

<!--
- Stack:
- Build / test / lint:
- Conventions worth knowing:
-->
