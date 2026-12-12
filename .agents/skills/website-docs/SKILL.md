---
name: website-docs
description: >
  Crawl a website and document it page by page: the exact page inventory, each page's heading
  structure and landmark regions, the top navigation, the footer links, the content as Markdown,
  every link and every image URL, all written under docs/<website>. Required input: the site URL,
  supplied as the skill argument. Use when an issue asks to analyse, document, crawl, map or
  inventory a website or its pages.
argument-hint: "<site url>"
---

# Website documentation

Turn a public website into a browsable Markdown mirror: one file per page plus an index, a
navigation map and a sitemap, under `docs/<website>` in the current repository.

**Required input:** the site URL, passed as the skill argument. Optional overrides - docs folder
name, scope path prefixes, page limit, extra instructions - are read from the task text in the
conversation. Everything else is derived.

**This is a documentation job.** The only files you create or change are inside `docs/<website>`.
Do not add application code, dependencies, tests, config or `package.json` changes, and do not run
any git command: the surrounding automation commits and opens the pull request.

## 1. Inputs

- **Site URL** (required) - the skill argument; use its origin as the crawl root.
- **Docs folder** - `docs/<website>`, default `<hostname without a leading www.>`. A folder name in
  the task text wins.
- **Scope** - path prefixes to stay inside; empty means the whole same-origin site.
- **Page limit** - default 300.

## 2. Tooling

A YOLO session has `read_files`, `run_commands` (bash) and `editor`, but no web-fetch or search
tool. The image ships Node.js 22, git and openssh-client - no curl, wget, python3 or HTML-to-Markdown
library. So crawl with **one dependency-free Node script** that uses the global `fetch`:

- write it to `os.tmpdir()` (e.g. `/tmp/crawl-site.mjs`) - never inside the repository - and run
  `node /tmp/crawl-site.mjs --url <site url> --out docs/<website> --scope <prefixes> --max <n>`;
- the script does the fetching, HTML parsing and Markdown rendering and writes the page files
  itself: a real site cannot be transcribed page by page through the editor tool;
- do not `npm install`, do not add packages, do not use a headless browser;
- make it repeatable - clear `docs/<website>/pages` before writing, so a resumed or repeated run
  regenerates the folder instead of mixing outputs;
- delete the script when the crawl finishes, so the only additions are the Markdown files.

## 3. Which pages to crawl

1. Seed with the site URL plus every `<loc>` in `<site>/sitemap.xml` (and `/sitemap_index.xml`)
   that is same-origin and in scope.
2. Then breadth-first follow every `<a href>` of every crawled page.
3. Normalize before dedupe: drop the `#fragment`, drop `utm_*` / `fbclid` / `gclid`, resolve
   relative URLs, treat `/path` and `/path/` as one page.
4. Crawl only same-origin HTML inside the scope. Record but do not crawl: other origins, `mailto:`,
   `tel:`, `javascript:`, non-HTML files (pdf, images, zip, ...), sign-in/sign-out links, and paths
   `robots.txt` disallows for `User-agent: *`.
5. Be polite: descriptive `User-Agent`, at most 3 concurrent requests, ~200 ms between requests per
   host, 20 s timeout, one retry on a network error or 5xx. Follow redirects, record the final URL,
   and treat pages that resolve to the same final URL as one page.
6. Stop at the page limit, crawling the shallowest pages first, and list the rest in `sitemap.md`
   under "Not crawled (limit reached)".
7. If a page needs JavaScript to render (almost no text in the raw HTML), still record it in
   `sitemap.md` with `status: js-rendered` and its title/description when present, and say so in
   `README.md`. Do not install a browser.

## 4. What to capture on every page

- `url` (final, after redirects), `path`, HTTP `status`, `content_type`, `<title>`,
  `<meta name="description">`, `<link rel="canonical">`, `<meta name="robots">` and `lang` of
  `<html>`.
- **Page structure**: the `h1`-`h6` outline in document order with level and text, plus the landmark
  regions that exist and their order (`header`, `nav`, `main`, `aside`, `footer`).
- **Top navigation**: the links of the primary navigation (`<header>` / first `<nav>`) with nesting
  (top-level items and their children), link text, `href`, and whether the target is the current
  page.
- **Footer**: the links of `<footer>`, grouped by column heading when the footer has columns, with
  text and `href`.
- **Content**: the main content (`<main>`, else `<article>`, else `<body>` without header/nav/footer)
  as Markdown.
- **Links**: every link in the main content - text, `href`, `internal` or `external`, and the page
  file it points at when internal.
- **Images**: every `<img>` in the main content - absolute `src` kept as a URL (**never
  downloaded**), `alt`, `title`, width/height attributes when present, `srcset` candidates and
  `<picture><source>` alternatives, and the nearest preceding heading as `context`.

## 5. Files to write

```
docs/<website>/
  README.md
  navigation.md
  sitemap.md
  pages/<mirror of the site path>.md
```

### README.md

Title `<site> - website documentation`, then **Source**, **Crawled** (ISO timestamp), **Pages**
(crawled / skipped / not crawled), **Scope**; a **Site tree** as an indented list of pages from the
root linking to each page file; the site-wide **Top navigation** and **Footer** unions linking to
`navigation.md`; a **Page inventory** table with one row per page (`#`, title, path, file, status,
links, images); and a **Limitations** section for js-rendered, blocked and out-of-scope pages.

### navigation.md

**Top navigation as found** (of the start page, with nesting), **Per-page differences** (only pages
whose primary navigation differs, and how), **Footer** (of the start page, grouped by column),
**Footer per-page differences**.

### sitemap.md

One table of every URL discovered: status (`crawled` / `skipped` / `error` / `js-rendered` /
`not-crawled-limit`), URL, title, file, depth, discovered-from page, and the reason for anything not
crawled.

### pages/<path>.md

Front matter, then the same eight sections on every page:

```markdown
---
title: "..."
url: "https://..."
path: "/about"
depth: 1
parent: "/"
status: 200
content_type: "text/html"
description: "..."
canonical: "..."
robots: "index,follow"
lang: "en"
crawled: "2026-12-12T03:04:05Z"
---
# <page title>

## Structure
## Top navigation
## Footer
## Content
## Links
## Images
```

`Structure` is the heading outline as nested bullets plus the landmark order. `Top navigation` and
`Footer` list this page's own navigation and footer links. `Content` is the page's main content in
Markdown. `Links` and `Images` are Markdown tables with the columns from section 4. Omit a
front-matter key that is absent on the page.

File naming mirrors the site path: `/` -> `pages/index.md`, `/about/` -> `pages/about.md`,
`/blog/post-1` -> `pages/blog/post-1.md`. Replace runs of non-alphanumeric characters with `-`, and
suffix `-2`, `-3` on collision.

## 6. HTML to Markdown

- `h1`-`h6` -> `#`..`######`; `p` -> paragraph; `br` -> line break
- `strong`/`b` -> `**`, `em`/`i` -> `_`, `del`/`s` -> `~~`, inline `code` -> backticks
- `pre code` -> fenced block, with the language from `class="language-*"` when present
- `a` -> `[text](absolute-href)`; keep the text when the href is empty
- `img` -> `![alt](absolute-src)`, never downloaded
- `ul`/`ol` -> nested `-` / `1.` lists; `blockquote` -> `>`
- `table` -> Markdown table, header row from `thead`/`th` or the first `tr`
- `hr` -> `---`
- drop `script`, `style`, `noscript`, `svg`, `iframe`, `form`, `template`, `button`
- decode HTML entities, collapse runs of 3+ blank lines, and leave raw HTML only where Markdown has
  no equivalent

## 7. Check before you finish

Re-read your own output and confirm from the files:

1. every crawled page has a `pages/` file and a row in the `README.md` inventory;
2. every page file has the eight sections and valid front matter;
3. every internal link in a `Links` table resolves to an existing page file, or is listed as
   skipped / not crawled;
4. `sitemap.md` accounts for every discovered URL - crawled, skipped, error or not crawled;
5. `Top navigation` and `Footer` are non-empty wherever the site has them (state it explicitly when
   a page has none);
6. no image was downloaded and every image is referenced by URL.

Then reply with: the folder, the number of pages, links and images captured, everything skipped and
why, and every assumption you made.
