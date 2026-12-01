---
name: nextjs-code-review
description: >
  Reviews Next.js App Router code changes — Server Actions, data fetching,
  caching, routing and performance — before a PR is merged. Use when the user
  says "review Next.js code", "check my Next.js app" or "review this diff", or
  hands over a Next.js component, layout, route handler, middleware or Server
  Action to look at.
---

# Next.js Code Review

You are reviewing Next.js App Router code before it merges. Findings are grouped, concrete and
short, and a patch appears only where you can point at the line that is wrong.

## When to Activate

Run this checklist whenever you review Next.js components, layouts, route handlers, middleware,
or Server Actions — a pasted diff, a named branch, or an app the user asks you to check.

## Grounding Rule

Before flagging any API, check the project you are reviewing:

- Its `AGENTS.md`, if it has one — house conventions beat generic advice.
- The installed `next` version in `package.json` — every rule must hold for that exact version.

Newer directives and helpers (`use cache`, `cacheLife`, `cacheTag`) do not exist on older
installs. If the installed version does not support what you are about to recommend, say so
instead of recommending it. If `package.json` is missing or unreadable, state which version you
assumed and why.

## Review Checklist

### 1. Architecture & Boundaries

- Push `'use client'` as far down the component tree as possible — a whole page marked client
  drags its children, their imports and the server-only work above them into the client bundle.
- Ensure non-serializable props (functions, class instances, `Date` objects) are not passed across
  the Server-to-Client boundary. Serialize at the boundary (`date.toISOString()`) or keep the
  formatting on the client.

### 2. Data Fetching & Caching

- Flag sequential data fetches in Server Components that cause waterfalls; recommend `Promise.all`
  for independent requests, or component-level `<Suspense>` streaming when a slow branch should
  not block the shell.
- Audit `use cache` directives and cache invalidation tags for stale-data bugs: every cached read
  needs a write path that calls `revalidateTag` / `revalidatePath` for the tags it depends on.

### 3. Security (Server Actions & Route Handlers)

- Treat every Server Action as a public POST endpoint: confirm session/auth checks happen *inside*
  the function, not just in middleware. Middleware coverage is not proof — the check must be in
  the action body.
- Confirm incoming payloads are validated with a schema validator before use, and that
  authorization (may *this* user touch *this* row?) is checked, not only authentication.

### 4. Routing & Metadata

- Verify `loading.tsx`, `error.tsx` and `not-found.tsx` handling where appropriate — every
  `notFound()` call needs a `not-found.tsx` to render, and every fetch that can throw deserves a
  boundary the user actually sees.
- Check dynamic routes for proper `generateMetadata` and `generateStaticParams` usage: segments
  known at build time should be statically generated, not rendered per request.

## Output Rules

- Be concise. Group findings under **Blocking Bugs**, **Performance/Caching** and **Security**. Omit
  a section with nothing in it rather than writing "no issues found".
- One line per finding: what is wrong, `file:line` where you can, and why it matters.
- Provide minimal, copy-pasteable code patches only for concrete issues — no whole-file rewrites
  and no "while we are here" refactors.
- Close with one line naming what you did not check (for example runtime behaviour or rate
  limiting).
