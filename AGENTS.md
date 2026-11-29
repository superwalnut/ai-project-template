# AGENTS.md

Working agreement for every AI agent (Cline, Codex, Cursor, Claude Code, Copilot) in this
repository. Read this before starting a task.

## Skills are installed — use them

Six skills ship in this repo at `.agents/skills/`. Cline discovers that directory automatically at
session start, so their names and descriptions are visible with nothing to install. If you are an
agent that reads a different directory (for example `.claude/skills`), look for these skills there
or tell the user they need copying.

**Rule: before you start a task, check the skill catalog. If a skill's description matches the
task, load that skill and follow it.** Do not paraphrase a skill from memory or skip it because
the task "looks small".

| Skill | Load it when |
|---|---|
| `ponytail` | **Default for all coding work** — writing, fixing, refactoring, reviewing code, choosing dependencies. Smallest complete change. |
| `grilling` | A plan, design or decision needs stress-testing through rounds of questions. |
| `grill-me` | The user says "grill me", or wants their plan sharpened before implementation. Runs `grilling`. |
| `grill-with-docs` | Same interview, but the decisions must leave ADRs and a glossary behind. Runs `grilling` + `domain-modeling`. |
| `domain-modeling` | Project terminology, `GLOSSARY.md`, or ADRs in `docs/adr/` are being created or changed. |
| `archify` | A diagram is wanted (architecture, workflow, sequence, dataflow, lifecycle, ERD, class, tree, timeline, waterfall) or an answer as a one-page HTML explainer. |

### How to load a skill

* **Cline:** invoke the `skills` tool with the skill name, or type `/skill-name` in chat.
* **Other agents:** call their equivalent skill/command tool with the skill name.

Vendored skills say "call the Skill tool" — that means the tool listed above. It is the same
tool under a different name per agent.

`grill-me` and `grill-with-docs` intentionally call other skills. Run the chain
(`grill-me` → `grilling`, `grill-with-docs` → `grilling` + `domain-modeling`) instead of
inlining the interview yourself.

## Default working loop

1. **Understand** — read the code the task touches. If the request is ambiguous or the design is
   risky, run `grill-me` (or `grill-with-docs` when the outcome should be documented) and wait for
   answers before writing code.
2. **Plan** — list the files, callers, tests and config the change must reach.
3. **Implement** — under `ponytail`: the smallest complete change, matching the conventions
   already in this repo. No unrequested abstractions, options or dependencies.
4. **Check** — run the build/tests/linters that exist here. Ponytail's rule still applies: new
   non-trivial logic gets one small test or self-check.
5. **Explain** — call `archify` when a diagram or shareable page genuinely helps. Skip it for
   prose-sized answers.

Never skip steps the user asked for to keep a diff small. "Lazy" means less code, not less care.

## Repo conventions

* Skills are vendored, unmodified copies. **Do not edit files under `.agents/skills/`** — put
  project-specific guidance in this file, or add a new skill of your own.
* Generated artifacts belong out of the tree: `archify` writes to `.archify/` (git-ignored).
* Diagram/explainer output is a build artifact of the conversation, not source. Commit only what
  the user asks to keep.
* Requires Node.js 18+ for `archify`; every other skill is plain Markdown.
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
