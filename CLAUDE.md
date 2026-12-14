---
slug: /CLAUDE
title: CLAUDE.md
description: Project-level guidance for Claude Code when working with deepaksood619.github.io Docusaurus knowledge base
created: 2026-04-15
updated: 2026-09-25
---

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> [!WARNING]
> **NEVER reference anything in `docs/office/` from any other note.** No links, no file paths, no names of office files, no "see private notes" pointers, and no copying office content into public notes. `docs/office/` is private (Google-Drive-synced, sensitive) and excluded from the build: a link into it breaks the build (`onBrokenMarkdownLinks: 'throw'`) and leaks private paths onto the public site. If a public note draws on office material, write the public facts directly and drop any pointer to the source. Never read or edit `docs/office/` without explicit approval.

**Office folder guidance (local only):** `docs/office/` holds private work and personal records and is gitignored. Its layout, conventions and handling rules are in `docs/office/CLAUDE.md`, which is loaded automatically when working inside that folder and is never committed. This pointer in `CLAUDE.md` is the single permitted outward reference to `docs/office/`; it does not apply to notes under `docs/`.

**Personal files go in `docs/office/`, never at the repo root or elsewhere in `docs/`.** Anything personal that Claude generates for the user (trip and flight research, bookings, family or finance details, scraped results saved for reuse) must be written as a new file inside `docs/office/` so it is gitignored and never committed or published. Creating new files there is fine; still never read or edit existing `docs/office/` files without explicit approval. If unsure whether something is personal, ask before saving it in the public `docs/` tree.

## Never commit unless explicitly asked

**Do not run `git commit` (or `git push`) in this repo unless the user explicitly asks in that message.** This overrides any general "commit after finishing work" habit or global instruction. Leave edits and new files uncommitted in the working tree and say so; the user commits themselves or asks. Approval for one commit does not carry over to the next. (Set Nov 2026 after a commit was made unasked and had to be reverted with `git reset`.)

## Project Overview

Personal knowledge base ("Deep Notes" / "Second Brain") built with Docusaurus 3.10, containing 2900+ markdown notes (~280k lines of prose) across 400+ folders, deployed to GitHub Pages at https://deepaksood619.github.io/. Content spans computer science, AI/ML, databases, algorithms, book summaries, economics, psychology, and more.

**Key characteristics:**

- Docs-only site: docs serve as the site root (`routeBasePath: '/'`, `blog: false`)
- Zettelkasten note-taking; primary editing in Obsidian, published via Docusaurus
- Auto-deploys on every push to `master`

## Development Commands

```bash
npm ci                       # Install dependencies (clean install)
npm start                    # Dev server with hot reload (http://localhost:3000)
npm run build                # Production build (fails on broken links)
npm run serve                # Serve the production build locally
npm run clear                # Clear Docusaurus cache (.docusaurus/)
pre-commit run --all-files   # Run all pre-commit hooks manually
```

**Docker alternative:** `docker-compose up` builds/serves via `Dockerfile` (see `docker-compose.yaml`).

**Environment:**

- Node.js ≥18 locally; CI builds on Node 21
- Large builds need memory: `NODE_OPTIONS=--max_old_space_size=4096` (set in CI; use locally if the build OOMs)
- No test suite — validation is the production build (broken links throw) plus pre-commit hooks

## Architecture

**`docusaurus.config.js`** is the single source of build behavior. Non-obvious pieces:

- **Rspack "faster" pipeline** (`future.faster`, Docusaurus 3.10+): Rspack bundler + persistent cache, parallel SSG worker threads, MDX cross-compiler cache, plus a custom inline webpack plugin disabling `concatenateModules` for faster rebuilds. This is why rebuilds are fast; don't remove without reason.
- **Search: Algolia** (`themeConfig.algolia`, index `deepaksood619io.tmp`). The `@easyops-cn/docusaurus-search-local` dependency is installed but its theme block is commented out — Algolia is the active search.
- **Math: KaTeX** via `remark-math` + `rehype-katex` (KaTeX CSS loaded from CDN); LaTeX math renders in notes.
- **Custom remark plugin** `src/remark/obsidian-image-paths.js` (registered as `beforeDefaultRemarkPlugins`): rewrites Obsidian-style image URLs (`media/<file>`) to the correct depth-relative path at build, so notes at any folder depth reference images the same way. See "Content" below.
- **Excluded from build** (`docs.exclude`): `**/office/**`, `**/flashcards.md`, `**/flashcards-*.md`. `/office` is the only Google-Drive-synced folder and holds sensitive data — never read or edit it without explicit approval.
- **Other plugins:** PWA (offline), ideal-image (responsive images, disabled in dev), gtag + Google Tag Manager, sitemap.
- **Link safety:** `onBrokenLinks: 'throw'` and `markdown.hooks.onBrokenMarkdownLinks: 'throw'` — any broken internal link fails the build.
- `showLastUpdateAuthor`/`showLastUpdateTime` are on, so the build needs full git history (CI checks out with `fetch-depth: 0`).

**Other source dirs:** `src/css/custom.css` (theme overrides); `sidebars.js` (a single autogenerated sidebar from the `docs/` tree — alphabetical, nested). `numberPrefixParser: false`, so numeric filename prefixes are kept literally — use them only for intentional ordering.

## Content

All content lives in `/docs`, organized into topic folders (`ai/`, `algorithms/`, `databases*/`, `data-warehouses/`, `devops/`, `cloud/`, `economics/`, `knowledge/`, `psychology/`, `book-summaries/`, `about-deepak-sood/`, …). The sidebar auto-generates from this structure.

**Images:** store in `docs/media/`; in markdown reference them Obsidian-style as `media/<file>` (or `../media/...`) — the remark plugin normalizes the path for the file's depth.

**Markdown/MDX, frontmatter, slugs, Obsidian CLI, and all content-authoring rules:** see [docs/CLAUDE.md](docs/CLAUDE.md). Project-wide invariants worth repeating: no H1 (title comes from frontmatter), never change an existing `slug` (breaks links), standard markdown links only (no `[[wikilinks]]`), always fence code blocks with a language, and escape `<`, `>`, `{...}` in prose for MDX.

**Automated note workflows** (project skills in `.claude/skills/`, invoked by slash command): `/note` (add & auto-categorize a topic), `/study` (interactive study + note update), `/flashcards` (LearnKit flashcards), `/company-analysis` (financial analysis into `economics/`), `/keep-cleanup` (monthly Google Keep export: plain links appended to `knowledge/links.md`, green links read and merged into notes).

## Vault Search (obsidian-hybrid-search)

`obsidian-hybrid-search` (see `docs/devops/ides/obsidian.md`) is installed globally (`npm install -g obsidian-hybrid-search`) and indexes the vault (`docs/`; the db lives at `docs/.obsidian-hybrid-search.db`, and result paths are vault-relative, e.g. `economics/...`, not `docs/economics/...`) with hybrid BM25 + local semantic embeddings (`Xenova/multilingual-e5-small`, no API key). It **cannot be registered as an MCP server** here — Confluent's Claude Code enterprise policy blocks `claude mcp add` at every scope (user/project/local). Use the CLI directly instead:

```bash
# from repo root, always point --db at the vault's db file
obsidian-hybrid-search --db docs/.obsidian-hybrid-search.db search "<query>"
obsidian-hybrid-search --db docs/.obsidian-hybrid-search.db read <vault-relative-path>
obsidian-hybrid-search --db docs/.obsidian-hybrid-search.db status   # indexed note/chunk counts
OBSIDIAN_VAULT_PATH="$PWD/docs" OBSIDIAN_INCLUDE_PATTERNS="<private-folder-glob>" obsidian-hybrid-search --db docs/.obsidian-hybrid-search.db reindex  # after bulk content changes
```

The index also covers the local-only private folder described in the office guidance above, because it is gitignored and the tool skips gitignored files by default. Every `reindex` must therefore set `OBSIDIAN_INCLUDE_PATTERNS` to that folder's glob (vault-relative: the folder name followed by `/**`), and `OBSIDIAN_VAULT_PATH` to the `docs/` directory, or those notes get dropped from the index. The db file is gitignored, so it is never committed or published. Treat search hits from the private folder as private: never quote, link or copy them into public notes.

**If the db is missing or search fails** (command not found, db not found, errors, empty or clearly irrelevant results, stale `last_indexed` in `status`): tell the user plainly that semantic search is not working and why, then fall back to `grep`/`Explore`, saying that you did. Never silently fall back or imply the search ran.

Prefer this over `grep`/`Explore` for semantic/fuzzy lookups across the vault (e.g. "find notes related to X" style queries) — it ranks by meaning, title, tags, and aliases, not just literal text match. General rule for this repo: **if a capability would normally be an MCP server and MCP registration is blocked by policy, fall back to invoking the same tool's CLI directly via Bash.**

## Monthly Google Keep Cleanup (`/keep-cleanup`)

The user exports two Google Keep docs as `.docx` into `~/Downloads` (`Google Keep Document - Links` and `... - Green Links`). Plain links are appended to `docs/knowledge/links.md`; green links are read and merged into notes. Full workflow, scripts and a "Learnings and Techniques" section are in `.claude/skills/keep-cleanup/SKILL.md`. The points that matter outside that skill:

- **The Keep export is newest-first and `links.md` is oldest-first**: reverse the block before appending, dedupe on the video id, and strip `?si=`/`?is=` params.
- **Transcripts at scale:** use the remote-debugging Chrome script (see the YouTube section below). yt-dlp 429s, raw caption URLs return nothing, the Playwright MCP browser gets HTTP 400, and Whisper loops on long or Hindi audio.
- **Keep the main context small:** have parallel subagents summarize batches of transcripts into scratchpad files (they must not edit the vault), then file the notes yourself, serially.
- **Shell gotchas on this machine:** zsh does not word-split variables (use `bash -c` for `pre-commit run --files ...`), there is no `timeout`, foreground `sleep` is blocked (use a background `until` loop), and the Playwright MCP leaves a `.playwright-mcp/` folder at the repo root that must be deleted, not committed.
- **Validation noise:** the link checker's 16 old broken `media/...` image links and the MDX checker's `docs/office/` errors are pre-existing; only errors in files you touched count (never open `docs/office/` files).

## Personal Google Drive Access

The Drive/Docs MCP connectors here are tied to the **Confluent** work account (`dsood@confluent.io`) and can't see the user's personal Drive (the `~/My Drive` mount is the work account too). For personal Drive/Sheets files, use the setup documented in `/Users/deepak/repos/personal/asset-allocation/CLAUDE.md` (sections "Diagnosing a live-sheet issue" and "Pushing this notebook's output without Colab"):

- **Service account (preferred, no browser login):** Cloud project `gsheets-510720` with the Sheets + Drive APIs enabled; the account is `sheets-writer@gsheets-510720.iam.gserviceaccount.com`. Its JSON key is `/Users/deepak/repos/personal/asset-allocation/gsheets-*.json` (gitignored; never print, copy, or commit it). Use it from that repo's venv: `/Users/deepak/repos/personal/asset-allocation/.venv/bin/python` has `gspread` and `google-auth`. `gspread.service_account(filename=...)` for Sheets; for Docs, use the Drive API (`files.export` with `mimeType=text/plain`) via `google.auth` `AuthorizedSession`.
- **It only sees files explicitly shared with its `client_email`.** To process a file, the user must share it (Viewer is enough to read) with that address. A file that isn't shared appears as "not found", not as a permission error.
- **Fallback:** `clasp` OAuth (own client secret `client_secret_*.json` in that repo, token in `~/.clasprc.json`) is scoped to Apps Script + Sheets, so it isn't a way into Docs. Otherwise ask the user to drop an export (`.docx`/`.txt`) in `~/Downloads`.
- Needs the user's go-ahead: using the key was blocked once by the auto-mode classifier as credential exploration. Ask before first use in a session, and only touch the specific files the user named.

## YouTube Transcript Extraction

When a note/study workflow needs a YouTube video's content (e.g. `/note <url>`), pull the transcript only — never download the full video just to read it. `yt-dlp`, `ffmpeg`, and `whisper-cpp` (`whisper-cli`) are installed via Homebrew for this.

0. **For more than a couple of videos, drive the user's own Chrome over remote debugging** (no rate limit): `.claude/skills/keep-cleanup/scripts/yt_transcripts_cdp.js` opens each watch page, clicks "Show transcript" and saves the transcript; setup steps are in `.claude/skills/keep-cleanup/SKILL.md` (§2a). It needs the user to start Chrome with `--remote-debugging-port=9222` and a separate `--user-data-dir`. yt-dlp's caption endpoint 429s after ~10 videos, a raw `timedtext` URL returns an empty body, and the Playwright MCP browser gets HTTP 400 from YouTube's transcript call. (If you combine yt-dlp's `--print` with `--skip-download`, add `--no-simulate`, or no subtitle file gets written.)

1. **Try captions first** (no download at all):

   ```bash
   yt-dlp --skip-download --write-auto-sub --sub-lang en --sub-format vtt -o "out.%(ext)s" "<url>"
   ```

   Strip the `.vtt` timestamps/tags down to plain text (dedupe consecutive repeated lines — auto-sub VTTs repeat lines across cue windows).

2. **If that 429s** (YouTube rate-limits the caption endpoint fairly easily, especially for Shorts — retries and alternate `player_client` values rarely help), fall back to local transcription instead of keeping retrying:

   ```bash
   yt-dlp -f bestaudio -x --audio-format wav -o "out.%(ext)s" "<url>"   # audio only, not the video
   ffmpeg -y -i out.wav -ar 16000 -ac 1 -c:a pcm_s16le out16k.wav        # whisper.cpp needs 16kHz mono
   whisper-cli -m ~/.cache/whisper/ggml-base.en.bin -f out16k.wav -otxt -of out --no-prints
   ```

   `whisper-cli` needs a GGML model file, which Homebrew does **not** bundle. The model lives at `~/.cache/whisper/ggml-base.en.bin` (~140MB) — **keep it there permanently and reuse it; never delete it or re-download it.** Only if the file is missing, fetch it once: `mkdir -p ~/.cache/whisper && curl -L -o ~/.cache/whisper/ggml-base.en.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.en.bin`.

3. **Clean up afterward:** delete the downloaded audio/video and intermediate wav/txt files (work in the scratchpad dir, not the working tree or `~/Downloads`) once the text is extracted and saved into the vault note. **Do not delete the Whisper model** in `~/.cache/whisper/`. Only the resulting markdown note is meant to persist in the repo.

## Deployment

`.github/workflows/deploy.yml` runs on push to `master` (or manual dispatch): `npm ci` → cache `.docusaurus`/`node_modules/.cache` → `npm run build` → publish `./build` to the `gh-pages` branch (peaceiris/actions-gh-pages, `force_orphan`). Served at https://deepaksood619.github.io/. `build-deploy.sh` is a manual fallback for the same gh-pages push.

## Pre-commit Hooks (`.pre-commit-config.yaml`)

Run automatically on commit:

- `markdownlint` + `markdownlint-fix` — lint/auto-fix markdown (config in `.markdownlint.jsonc`)
- `check-markdown-links` → `check-markdown-links.js` — custom internal-link validator
- `docusaurus-mdx-checker` → `npx docusaurus-mdx-checker` — catches MDX-incompatible syntax before it breaks the build
- `black` — formats any Python
- pre-commit-hooks: large-file, trailing-whitespace, end-of-file-fixer, check-yaml, merge-conflict, case-conflict, `detect-aws-credentials`, `detect-private-key`

Bypass (discouraged): `git commit --no-verify`. **Never auto-commit — commit only when the user explicitly asks** (see docs/CLAUDE.md).

## CLAUDE.md Hierarchy

Claude Code loads every CLAUDE.md from the root down to the working directory; inner files extend and override outer ones.

```text
CLAUDE.md                                  # this file — project infrastructure (build, deploy, config)
docs/CLAUDE.md                             # content infrastructure — Obsidian CLI, markdown/MDX rules
docs/economics/CLAUDE.md                   # financial KB
docs/economics/company-analysis/CLAUDE.md  # company analysis
docs/education/CLAUDE.md                   # education research wiki
docs/ideas/CLAUDE.md                       # startup research
```

Create a domain CLAUDE.md only for **LLM-maintained** KBs — where Claude authors structured content, maintains cross-references, and follows templates (e.g. `economics/`, `education/`, `ideas/`). Passive note collections (`ai/`, `databases/`, `algorithms/`, `book-summaries/`, …) need none; they inherit `docs/CLAUDE.md`.

## Working Directory

Open Claude Code at the project root for full git and build visibility; `cd` into a subfolder (e.g. `docs/economics`) to focus context — the hierarchy loads automatically.
