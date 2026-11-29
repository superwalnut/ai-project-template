# ai-project-template

A GitHub **template repository** with agent skills pre-installed, so a freshly created repo is
productive on the first clone — no per-project skill setup.

Click **Use this template → Create a new repository**, open it in VS Code with Cline, and the
skills below are already discoverable. `AGENTS.md` tells the agent when to use them.

## What's inside

| Path | Purpose |
|---|---|
| `AGENTS.md` | Workspace rules read by Cline and other agents. Contains the skill-routing table and the default working loop. |
| `.agents/skills/<name>/SKILL.md` | Six vendored skills, unmodified, in the shared `.agents/skills` location. |
| `.gitignore` | Keeps `.archify/` diagram output and `node_modules/` out of the repo. |
| `.gitattributes` | LF normalization so vendored skill scripts stay byte-stable. |

## Skills

| Skill | What it does | When the agent loads it |
|---|---|---|
| [`ponytail`](.agents/skills/ponytail/SKILL.md) | Lazy-senior-dev mode: the smallest change that fully solves the task, with levels `lite`/`full`/`ultra`. | Default for any coding task. |
| [`grilling`](.agents/skills/grilling/SKILL.md) | Relentless rounds of questions that stress-test a plan as a design tree. | Planning, design decisions, ambiguous requests. |
| [`grill-me`](.agents/skills/grill-me/SKILL.md) | Entry point for the interview. Delegates to `grilling`. | "grill me", "stress-test this plan". |
| [`grill-with-docs`](.agents/skills/grill-with-docs/SKILL.md) | The interview plus ADRs and a glossary as decisions land. Delegates to `grilling` + `domain-modeling`. | Design work that must be documented. |
| [`domain-modeling`](.agents/skills/domain-modeling/SKILL.md) | Sharpens terminology, writes `GLOSSARY.md` and `docs/adr/NNNN-*.md`. | Naming, glossary, architecture decisions. |
| [`archify`](.agents/skills/archify/SKILL.md) | Standalone HTML diagrams — architecture, workflow, sequence, dataflow, lifecycle, ERD, class, tree, timeline, waterfall — plus one-page explainers. | Any request to draw, visualize, or explain a system. |

`grill-me` and `grill-with-docs` are thin entry points: they work only if `grilling` and
`domain-modeling` are present, which is why all six are vendored together.

## How discovery works

Cline scans these directories at session start and exposes each skill's name and description:

| Scope | Directories |
|---|---|
| Project | `.clinerules/skills/`, `.cline/skills/`, `.claude/skills/`, `.agents/skills/` |
| Global | `~/.cline/skills/`, `~/.agents/skills/` |

`.agents/skills/` is used here because it is the cross-agent convention used by skill installers,
and Cline reads it (verified in 4.1.28). Copying the skills into `.cline/skills/` or
`.claude/skills/` as well would duplicate ~17 MB for no gain — do it only if you switch to an agent
that reads those directories exclusively.

Skills load in three stages — metadata always, `SKILL.md` when triggered, bundled resources only
when referenced — so a dormant skill costs roughly 100 tokens.

## Verify after creating a repo

1. Open Cline → scale icon → **Skills** tab: the six skills are listed.
2. Type `/` in chat to see them as slash commands.
3. Ask *"grill me on <a design>"*, *"draw an architecture diagram of this repo"*, or simply hand
   it a coding task — `AGENTS.md` routes the work to `ponytail`.

## Add or remove skills

**Add:** create `.agents/skills/my-skill/SKILL.md`. The frontmatter `name` must equal the
directory name, and `description` should say *when* to use it (max 1024 characters). Add a row to
the routing table in `AGENTS.md` so the agent actually reaches for it.

**Remove:** delete the directory and its `AGENTS.md` row. If you remove `grilling` or
`domain-modeling`, also remove `grill-me` and `grill-with-docs`.

## Updating vendored skills

Skills are plain files, so updating means overwriting the directory from upstream at a pinned
commit. Example for the Matt Pocock skills:

```powershell
$sha = '<commit-sha>'
$base = "https://raw.githubusercontent.com/mattpocock/skills/$sha"
Invoke-WebRequest "$base/skills/productivity/grilling/SKILL.md" -OutFile .agents/skills/grilling/SKILL.md
```

`archify` ships its own CLI, so it can also be refreshed with `npx skills add tt-a1i/archify`.
After updating, record the new ref in the provenance table below.

## Provenance and licenses

Vendored files are byte-for-byte copies of upstream; this template adds no modifications.

| Skill | Upstream | Ref | License |
|---|---|---|---|
| `ponytail` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `ebd8654` | MIT |
| `grilling`, `grill-me`, `grill-with-docs`, `domain-modeling` | [mattpocock/skills](https://github.com/mattpocock/skills) | `bbadaa6` | MIT |
| `archify` | [tt-a1i/archify](https://github.com/tt-a1i/archify) | v3.2 | MIT (see [LICENSE](.agents/skills/archify/LICENSE)) |

`archify` is ~17 MB because it bundles renderers, schemas and pre-rendered example diagrams; it is
the only skill that needs Node.js 18+. Everything else is Markdown.

## Known limitations

* **`archify` on Windows:** version 3.2 can fail at the last step of `render` / `validate` /
  `finalize` with `output/target-changed` ("candidate-identity-changed"). Reproduced on Windows 11
  with Node 22.12 using the pristine upstream copy, so it is not caused by this template — the
  skill's atomic-output guard could not verify file identity there. Try running the command under
  WSL, or install a newer `archify` release.
* `grill-me`, `grill-with-docs`, `grilling` and `domain-modeling` set
  `disable-model-invocation: true` upstream. Cline 4.1.28 does not read that key, so those skills
  can also trigger from a matching description; `AGENTS.md` keeps the routing intentional.

