# ai-project-template

A GitHub **template repository** with agent skills pre-installed, so a freshly created repo is
productive on the first clone — no per-project skill setup.

Click **Use this template → Create a new repository**, open it in VS Code with Cline, and the
skills below are already discoverable. `AGENTS.md` tells the agent when to use them.

## What's inside

| Path | Purpose |
|---|---|
| `AGENTS.md` | Workspace rules read by Cline and other agents. Contains the skill-routing table and the default working loop. |
| `.agents/skills/<name>/SKILL.md` | Seventeen skills in the shared `.agents/skills` location: fifteen vendored copies, unmodified, plus `nextjs-code-review` and `website-docs`, authored here. |
| `.gitignore` | Keeps `.archify/` diagram output and `node_modules/` out of the repo. |
| `.gitattributes` | LF normalization so vendored skill scripts stay byte-stable. |

## Skills

| Skill | What it does | When the agent loads it |
|---|---|---|
| [`ponytail`](.agents/skills/ponytail/SKILL.md) | Lazy-senior-dev mode: the smallest change that fully solves the task, with levels `lite`/`full`/`ultra`. | Default for any coding task. |
| [`code-simplifier`](.agents/skills/code-simplifier/SKILL.md) | Simplifies recently changed code for clarity and consistency without changing behaviour. Based on Anthropic's code-simplifier agent. | After implementing, before review. |
| [`grilling`](.agents/skills/grilling/SKILL.md) | Relentless rounds of questions that stress-test a plan as a design tree. | Planning, design decisions, ambiguous requests. |
| [`grill-with-docs`](.agents/skills/grill-with-docs/SKILL.md) | The interview plus ADRs and a glossary as decisions land. Delegates to `grilling` + `domain-modeling`. | Design work that must be documented. |
| [`domain-modeling`](.agents/skills/domain-modeling/SKILL.md) | Sharpens terminology, writes `GLOSSARY.md` and `docs/adr/NNNN-*.md`. | Naming, glossary, architecture decisions. |
| [`skill-creator`](.agents/skills/skill-creator/SKILL.md) | Anthropic's skill authoring toolkit: guidance, init/package/validate scripts, eval harness. | Creating or editing a skill. |
| [`archify`](.agents/skills/archify/SKILL.md) | Standalone HTML diagrams — architecture, workflow, sequence, dataflow, lifecycle, ERD, class, tree, timeline, waterfall — plus one-page explainers. | Any request to draw, visualize, or explain a system. |
| [`graphify`](.agents/skills/graphify/SKILL.md) | Turns a repo or corpus into a persistent knowledge graph — god nodes, communities, query/path/explain — with HTML, GraphRAG JSON and a report. | Codebase, architecture or "how does this relate" questions; anything under `graphify-out/`. |
| [`ui-ux-pro-max`](.agents/skills/ui-ux-pro-max/SKILL.md) | UI/UX design intelligence over local searchable data: 79 styles, 192 palettes, 74 font pairings, 119 UX rules, 22 stacks. | Designing, building, reviewing or fixing any interface. |
| [`web-design-guidelines`](.agents/skills/web-design-guidelines/SKILL.md) | Reviews UI code against the pinned Vercel Web Interface Guidelines snapshot, reporting `file:line` findings. | UI review, accessibility or UX audit. |
| [`nextjs-code-review`](.agents/skills/nextjs-code-review/SKILL.md) | Pre-merge review checklist for Next.js App Router code: server/client boundaries, request waterfalls, cache tags, Server Action auth, routing and metadata — findings grouped into blocking, performance and security. | Reviewing a Next.js diff before merge. |
| [`website-docs`](.agents/skills/website-docs/SKILL.md) | Crawls a site into a Markdown mirror under `docs/<website>`: page inventory, heading and landmark structure, top navigation, footer, content as Markdown, every link and image URL. | An issue asks to analyse, document, crawl, map or inventory a website or its pages. |
| [`vercel-react-best-practices`](.agents/skills/vercel-react-best-practices/SKILL.md) | Vercel Engineering's React/Next.js performance rules — 76 rule files across async, bundle, client, JS, rendering, re-render and server. | Writing, reviewing or refactoring React/Next.js code. |
| [`vercel-composition-patterns`](.agents/skills/vercel-composition-patterns/SKILL.md) | React composition patterns that scale: compound components, explicit variants, children over render props, state/context interfaces. | Designing or refactoring component APIs. |
| [`supabase-postgres-best-practices`](.agents/skills/supabase-postgres-best-practices/SKILL.md) | Supabase/Postgres rules for schema, indexes, queries, connections, locking, RLS and monitoring. | Any SQL, schema or RLS work. |
| [`next-dev-loop`](.agents/skills/next-dev-loop/SKILL.md) | Verifies a change in a running app via Next.js's `/_next/mcp` endpoint instead of trusting a compile. | After editing app code in a Next.js app. |
| [`vercel-optimize`](.agents/skills/vercel-optimize/SKILL.md) | Cost/performance audits from live Vercel metrics, usage, project config and a code scan, producing ranked recommendations. | A deployment is slow or expensive. |

For a Next.js + Supabase app on Vercel the five stack skills are ordered: **build** with
`vercel-react-best-practices` / `vercel-composition-patterns` / `supabase-postgres-best-practices`,
**verify** with `next-dev-loop`, then **optimize** with `vercel-optimize`.

`grill-with-docs` is a thin entry point: it works only if `grilling` and `domain-modeling` are
present, which is why all three are vendored together.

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

1. Open Cline → scale icon → **Skills** tab: the skills are listed.
2. Type `/` in chat to see them as slash commands.
3. Ask *"grill me on <a design>"*, *"draw an architecture diagram of this repo"*, or simply hand
   it a coding task — `AGENTS.md` routes the work to `ponytail`.

## Add or remove skills

**Add:** create `.agents/skills/my-skill/SKILL.md`. The frontmatter `name` must equal the
directory name, and `description` should say *when* to use it (max 1024 characters). Add a row to
the routing table in `AGENTS.md` so the agent actually reaches for it.

**Remove:** delete the directory and its `AGENTS.md` row. If you remove `grilling` or
`domain-modeling`, also remove `grill-with-docs`.

## Updating vendored skills

Skills are plain files, so updating means overwriting the directory from upstream at a pinned
commit. Example for the Matt Pocock skills:

```powershell
$sha = '<commit-sha>'
$base = "https://raw.githubusercontent.com/mattpocock/skills/$sha"
Invoke-WebRequest "$base/skills/productivity/grilling/SKILL.md" -OutFile .agents/skills/grilling/SKILL.md
```

Two skills have their own installers, which are the safer way to refresh them:

* `archify` — `npx skills add tt-a1i/archify`
* `ui-ux-pro-max` — `npm i -g ui-ux-pro-max-cli` then `uipro init -a universal` (installs the whole
  seven-skill family: `ui-ux-pro-max`, `design`, `design-system`, `brand`, `banner-design`,
  `ui-styling`, `slides`; this template keeps only `ui-ux-pro-max`, which is self-contained)

After updating, record the new ref in the provenance table below.

## Provenance and licenses

Vendored files are byte-for-byte copies of upstream; this template adds no modifications.
`nextjs-code-review` and `website-docs` are the exceptions: they have no upstream and are written in
this repository.

| Skill | Upstream | Ref | License |
|---|---|---|---|
| `ponytail` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `ebd8654` | MIT |
| `grilling`, `grill-with-docs`, `domain-modeling` | [mattpocock/skills](https://github.com/mattpocock/skills) | `bbadaa6` | MIT |
| `archify` | [tt-a1i/archify](https://github.com/tt-a1i/archify) | v3.2 | MIT (see [LICENSE](.agents/skills/archify/LICENSE)) |
| `graphify` | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | `5d962d2` (`v8`) | Apache-2.0 |
| `ui-ux-pro-max` | [`ui-ux-pro-max-cli`](https://www.npmjs.com/package/ui-ux-pro-max-cli) | 2.15.0 | MIT |
| `web-design-guidelines`, `vercel-react-best-practices`, `vercel-composition-patterns`, `vercel-optimize` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `5a37a63` | repo declares none; `react-best-practices` and `composition-patterns` carry `license: MIT` in `SKILL.md` |
| `supabase-postgres-best-practices` | [supabase/agent-skills](https://github.com/supabase/agent-skills) | `c9be0e9` | MIT |
| `next-dev-loop` | [vercel/next.js](https://github.com/vercel/next.js) | `fd0e5c2` (`canary`) | MIT |
| `code-simplifier` | [getsentry/skills](https://github.com/getsentry/skills) | `a582c51` | Apache-2.0 (based on [Anthropic's agent](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md)) |
| `skill-creator` | [anthropics/skills](https://github.com/anthropics/skills) | `e4bb5d9` | Apache-2.0 (see [LICENSE.txt](.agents/skills/skill-creator/LICENSE.txt)) |
| `nextjs-code-review` | none — written for this template | — | follows this repository |
| `website-docs` | none — written for this template | — | follows this repository |

Size and runtime: `archify` is ~17 MB (renderers, schemas, pre-rendered examples) and needs Node.js
18+. `ui-ux-pro-max` is ~3.4 MB of searchable CSV data plus Python scripts. `skill-creator` ships
Python scripts and an eval viewer. `vercel-optimize` is the largest of the stack skills (~150 files of
Node scripts and reference docs) and needs Vercel CLI v53+ on a linked project. `graphify` bootstraps
its own CLI with `uv tool install graphifyy`. `next-dev-loop` needs Next.js 16.3+ with Turbopack and a
running `next dev`. The remainder is Markdown.

Two directories are renamed relative to upstream: `skills/react-best-practices` and
`skills/composition-patterns` are installed as `vercel-react-best-practices` and
`vercel-composition-patterns`, because Cline requires the directory name to equal the frontmatter
`name`. File contents are untouched.

## Known limitations

* **`archify` on Windows:** version 3.2 can fail at the last step of `render` / `validate` /
  `finalize` with `output/target-changed` ("candidate-identity-changed"). Reproduced on Windows 11
  with Node 22.12 using the pristine upstream copy, so it is not caused by this template — the
  skill's atomic-output guard could not verify file identity there. Try running the command under
  WSL, or install a newer `archify` release.
* `grill-with-docs`, `grilling` and `domain-modeling` set `disable-model-invocation: true` upstream.
  Cline 4.1.28 does not read that key, so those skills can also trigger from a matching description;
  `AGENTS.md` keeps the routing intentional.
* `skill-creator`'s `scripts/quick_validate.py` opens files with the platform default encoding. On
  Windows set `PYTHONUTF8=1` first, otherwise UTF-8 skills fail with `UnicodeDecodeError`. It is also
  stricter than Cline's loader: `ponytail` (`argument-hint`) and `grill-with-docs`
  (`disable-model-invocation`) are reported as unknown frontmatter keys, yet load normally because
  Cline only requires `name` and `description`.

