---
slug: /CLAUDE
title: claude.md
description: Content infrastructure guidance for Obsidian vault management and markdown formatting
created: 2026-04-15
updated: 2026-09-21
---

**Inherits:** Project infrastructure from [root CLAUDE.md](CLAUDE.md)

Content infrastructure guidance for working with 2900+ markdown notes in Obsidian vault.

## Quick Reference

**Vault Path:** `/Users/deepak/deepaksood619.github.io/docs`

**Obsidian CLI:** `/Applications/Obsidian.app/Contents/MacOS/Obsidian`

**Full Obsidian CLI Documentation:** [Obsidian](devops/ides/obsidian.md) - Complete command reference with 100+ examples

## How to Navigate This Knowledge Base

**Strategy: Layered search from semantic → specific**

### Step 1: Start with Semantic Search (Primary)

Use Obsidian Hybrid Search MCP for concept-based discovery:

**Health check (do this before relying on semantic search):**

- **Not installed** — if the `mcp__obsidian-hybrid-search__*` tools aren't available, tell the user up front (don't silently fall back to grep). Setup: see [Obsidian Hybrid Search](devops/ides/obsidian.md#obsidian-hybrid-search--vector-db--knowledge-base--embeddings); register with `OBSIDIAN_VAULT_PATH` set to the repo root (`/Users/deepaksood/deepaksood619.github.io`, where `.obsidian-hybrid-search.db` lives).
- **Stale index** — check `last_indexed` via `npx -y -p obsidian-hybrid-search@latest obsidian-hybrid-search status` (run from the repo root). If it's more than **15 days** old, tell the user and offer to run `obsidian-hybrid-search reindex` (incremental; uses local `Xenova/multilingual-e5-small` embeddings stored in sqlite-vec).

```bash
# Find content by concept, not exact keywords
mcp__obsidian-hybrid-search__search(
  query="your concept or question",
  limit=10
)

# Examples:
"hierarchical configuration patterns"  # → CLAUDE.md, nested configs
"performance optimization techniques"   # → across devops, databases, ai
"version control best practices"       # → git workflows, CI/CD
"knowledge management systems"          # → wikis, Obsidian, research
```

**When to use:** Almost always - start here for finding content

**Why:** Understands concepts, finds related content across folders without exact keyword matches

### Step 2: Augment with Text Search (When Needed)

Use when you need exact keywords or phrases:

```bash
# Obsidian CLI keyword search
/Applications/Obsidian.app/Contents/MacOS/Obsidian search query="exact phrase" vault="$VAULT"

# Or Bash grep for patterns
grep -r "specific_function_name" docs/
grep -r "CRITICAL:" docs/CLAUDE.md
```

**When to use:**

- Looking for specific code/function names
- Finding exact error messages
- Searching for specific commands or syntax
- Known exact phrase you're looking for

### Step 3: Use File Structure Heuristics

Understand the taxonomy to browse directly:

```bash
# Tool configs → devops/ides/
ls docs/devops/ides/

# AI/LLM topics → ai/llm/
ls docs/ai/llm/

# LLM-maintained KBs → economics/, education/, ideas/
ls docs/economics/
ls docs/education/
ls docs/ideas/

# Find by pattern
find docs/ -name "*claude*"
find docs/ -name "*config*"
```

**When to use:**

- You know the general category/folder
- Browsing related content
- Understanding vault organization

### Step 4: Read Similar Files for Context

Once you find one relevant file, explore its neighborhood:

```bash
# Find backlinks (what links TO this file)
mcp__obsidian-hybrid-search__read(paths=["file.md"], related=true)

# Or use Obsidian CLI
/Applications/Obsidian.app/Contents/MacOS/Obsidian backlinks path="file.md" vault="$VAULT"
/Applications/Obsidian.app/Contents/MacOS/Obsidian links path="file.md" vault="$VAULT"

# Check siblings in same folder
ls -la "$(dirname path/to/file.md)"
```

**When to use:**

- Found one relevant file, need related content
- Building context around a topic
- Following knowledge graph connections

### Decision Tree

```text
Need to find content?
├─ Conceptual/topic-based? → Use semantic search (Step 1)
├─ Exact keyword/phrase? → Use text search (Step 2)
├─ Know the category? → Use file structure (Step 3)
└─ Found one file, need related? → Use graph navigation (Step 4)
```

### Example Workflow

**Task:** Find best practices for organizing documentation

```bash
# Step 1: Semantic search
mcp__obsidian-hybrid-search__search(
  query="documentation organization best practices"
)
# → Finds: CLAUDE.md files, Obsidian guides, knowledge management

# Step 2: (Optional) Exact phrase search if needed
/Applications/Obsidian.app/Contents/MacOS/Obsidian search query="best practices" vault="$VAULT"

# Step 3: Browse category if you know it
ls docs/devops/ides/  # → claude-md-best-practices.md, obsidian.md

# Step 4: Find related content
mcp__obsidian-hybrid-search__read(
  paths=["devops/ides/claude-md-best-practices.md"],
  related=true
)
# → Shows backlinks and outgoing links
```

## Critical Rules

### 1. Prefer Obsidian CLI Over Direct File Operations

Direct Read/Write/Edit bypass link graph updates, backlink maintenance, cache invalidation.

**Exception:** Bulk operations (100+ files) where CLI is too slow.

### 2. NEVER Auto-Commit to Git

**CRITICAL:** Never run `git commit` automatically. Always require explicit user approval.

- ❌ Don't commit after edits
- ❌ Don't commit in loops/workflows
- ✅ Only commit when user explicitly asks: "commit these changes"

### 2.5. NEVER Delete Content During Reorganization

**CRITICAL:** When reorganizing files, NEVER delete links or content without user confirmation. Only reorganize, move, or split into multiple files.

- ❌ Don't delete links, references, or content during reorganization
- ✅ Only reorganize/move content to different sections or files
- ✅ Split large files into multiple smaller files if needed
- ✅ Ask before deleting anything

**Sidebar ordering during reorganization:**

- Use numbered prefixes (`01-`, `02-`, `03-`) for files that need specific ordering
- Preserves order in both Docusaurus sidebar and Obsidian file list
- Example: `01-introduction.md`, `02-core-concepts.md`, `03-advanced.md`
- Only use when explicit ordering is important (tutorials, guides, sequential content)

**Folder audit when adding files:**

- After creating a new file, audit the containing folder
- Check if reorganization is needed (grouping related files)
- Check if recategorization is needed (file belongs in different folder)
- Check if new subfolder structure would improve organization
- Suggest changes but always confirm before reorganizing

### 2.6. Write Evergreen Notes Only

**CRITICAL:** Only write notes that are evergreen facts, learnings, and reference material. Temporary/contextual information stays in chat.

**Write to notes (✅):**

- Permanent facts and concepts
- Technical documentation and how-tos
- Best practices and patterns
- Reference material and guides
- Learnings that will be useful later

**Keep in chat only (❌):**

- Temporary analysis or investigation results
- Context-specific debugging output
- One-time answers to specific questions
- Transient project status or progress updates
- Session-specific reasoning or thought process

**Rule of thumb:** If it won't be useful in 6 months, keep it in chat.

### 3. Markdown Formatting (Docusaurus)

**Page structure:**

- NO H1 heading (title comes from frontmatter)
- Blank lines between all blocks (paragraphs, lists, code, tables)
- Natural language slugs: `/topic-name` NOT `/folder/path/topic-name`
- **No hard-wrapped lines within a paragraph or list item** — write each paragraph/bullet as one continuous line, however long, and let the editor/browser soft-wrap it. Don't break a sentence across multiple source lines with a manual line break (the "pasted from an LLM" look: a bullet's text continuing on the next line indented under it). One list item = one line.

**Code blocks:**

- Always specify language: ```python,```bash, ```javascript
- For plain text blocks, use ```text (not unfenced)
- NEVER use unfenced code blocks - they break Docusaurus rendering

**MDX compatibility:**

- Escape `<` `>` with backticks: `<50`, `>100`
- Don't use `[]` square brackets without escaping

**Links:**

- Standard markdown only (no wikilinks `[[]]`)
- Use relative paths for internal links
- Full documentation: See "Markdown Writing Guidelines" section below

**Content length (IMPORTANT):**

- **Be concise** - Only add core/relevant content
- Extract essential information, not entire articles
- Target: ~50-150 lines for most topics
- Additional resources → "Links" or "Further Reading" section

**Small content handling (CRITICAL):**

- **If content is small** (one paragraph, `<10` lines): DO NOT create new file
- **Instead:** Add as condensed paragraph in most relevant existing file
- **Format:** Bold topic name at start, then condensed summary with source link
- **Example:** `**Topic Name:** Brief explanation... [Source](url)`
- **Only create new file when:** Have substantial content (50+ lines) or expect to add more material later

### 4. Semantic Search Available

**Use Obsidian Hybrid Search MCP for finding content:**

```bash
# Semantic search - understands concepts, not just keywords
mcp__obsidian-hybrid-search__search(query="hierarchical configuration", limit=5)

# Example queries:
"project setup and configuration"     # → finds CLAUDE.md, settings
"version control workflows"            # → finds git, CI/CD content
"performance optimization"             # → finds across devops, databases, ai
"organizing documentation"             # → finds Obsidian, wikis, knowledge bases
```

**Modes:** Hybrid (semantic + BM25 + fuzzy title), semantic-only, keyword-only, title-matching

**This solves:** Finding conceptually related content across different folders without exact keyword matches.

### 5. Content Taxonomy

**LLM-Maintained Knowledge Bases** (have CLAUDE.md):

- `economics/` - Financial research, company analysis, taxation
- `economics/company-analysis/` - Fundamental/technical analysis
- `education/` - Education startup research wiki
- `ideas/` - Multi-domain startup research

**Passive Note Collections** (inherit from this file):

- `ai/`, `databases/`, `algorithms/`, `book-summaries/`, etc.
- No CLAUDE.md needed - automatically inherit all rules

**Tool Configuration:**

- `devops/ides/` - IDE configs, editor settings, tool integrations

## Obsidian CLI Usage

**Command syntax:** `key=value` pairs (NOT `--flags`)

```bash
VAULT="/Users/deepak/deepaksood619.github.io/docs"
/Applications/Obsidian.app/Contents/MacOS/Obsidian <command> vault="$VAULT" key="value"
```

**Essential commands:**

```bash
# Search
/Applications/Obsidian.app/Contents/MacOS/Obsidian search query="text" vault="$VAULT"

# Read file
/Applications/Obsidian.app/Contents/MacOS/Obsidian read path="file.md" vault="$VAULT"

# Create file
/Applications/Obsidian.app/Contents/MacOS/Obsidian create path="new.md" content="text" vault="$VAULT"

# Append content
/Applications/Obsidian.app/Contents/MacOS/Obsidian append path="file.md" content="text" vault="$VAULT"

# Find backlinks
/Applications/Obsidian.app/Contents/MacOS/Obsidian backlinks path="file.md" vault="$VAULT"

# Find broken links
/Applications/Obsidian.app/Contents/MacOS/Obsidian unresolved vault="$VAULT"

# Reload vault
/Applications/Obsidian.app/Contents/MacOS/Obsidian reload vault="$VAULT"
```

**Full command reference:** [Obsidian](devops/ides/obsidian.md) - 200+ lines with search, navigation, graph, tags, properties, utilities

## Markdown Writing Guidelines for Docusaurus

### Frontmatter (Required)

```markdown
---
slug: /natural-language-topic-name
title: Descriptive Title
description: One-line summary
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

**YAML safety (a recurring break):** never put `:` (colon + space) or `#` inside an unquoted `title:` or `description:` value; YAML reads it as a nested key and the page fails to build. Rephrase (use `?`, `-`, a comma or `and`) or wrap the whole value in double quotes. Re-check `title`/`description` of every new file before saving.

**Slug rules:**

- **NEVER update existing slugs** - Changing a slug breaks all existing links to that page
- Use natural language: `/claude-md-best-practices`
- NOT folder-based: `~/devops/ides/claude-md-best-practices~`
- **SEO-friendly:** Include descriptive keywords for better search visibility
  - ✅ Good: `/json-web-key-sets-jwks` (includes full name + acronym)
  - ✅ Good: `/hyperloglog-cardinality-estimation` (includes algorithm + purpose)
  - ❌ Avoid: `/jwks` (acronym only, poor SEO)
  - ❌ Avoid: `/hyperloglog` (missing context)
- Prevents 404s when files move

**MANDATORY pre-create check (a recurring mistake, so check every time, not just when it "feels" folder-like):** before writing a new file's frontmatter, or running `Obsidian create`/`Write`, read the slug you're about to use and confirm it does **not** start with any `docs/` top-level or intermediate folder/category name — `ai/`, `ideas/`, `economics/`, `education/`, `technologies/`, `knowledge/`, `psychology/`, `book-summaries/`, etc. — or any subfolder segment (`personal-finance/`, `retirement-planning/`, `pedagogy/`, ...). The slug is a flat, natural-language phrase with **zero path segments**, full stop, regardless of which folder the file physically lives in.

  - ❌ Wrong: `/ideas/healthy-ingredient-transparent-restaurant-platform` (category prefix `ideas/` - this exact mistake happened once already)
  - ❌ Wrong: `/ai/post-agi-economy-human-work` (category prefix `ai/`)
  - ❌ Wrong: `/economics/personal-finance/retirement-planning/fire-financial-independence` (full folder path as slug - several older files in this vault do this; it is wrong, don't copy the pattern even though precedent exists)
  - ✅ Right: `/healthy-ingredient-transparent-restaurant-platform`
  - ✅ Right: `/post-agi-economy-human-work`
  - Do not pattern-match off a neighboring file's existing slug to decide the format - some older files in this vault predate this rule and still use folder-based slugs. Judge each new slug only against the rule above, never against nearby examples.

### Page Structure

```markdown
---
title: My Topic
---

Content starts here... (NO H1 heading!)

## First Section

Paragraph with blank line before and after.

- List item 1
- List item 2

More content.
```

### Code Blocks

```markdown
​```python
def hello():
    print("world")
​```
```

**Supported languages:** python, bash, javascript, typescript, java, go, rust, sql, json, yaml, xml, markdown, jsx, tsx, shell, sh

### MDX Compatibility

❌ Wrong:

```markdown
Value <50 or >100
```

✅ Correct:

```markdown
Value `<50` or `>100`
```

**Never use bare curly braces `{...}` in prose** — MDX parses `{...}` as a JS expression and tries to compile its contents with acorn. Plain-English text inside braces (e.g. `{last successful sync timestamp}`) is not valid JS and fails the build with "Could not parse expression with acorn".

❌ Wrong:

```markdown
Surface "data as of {last successful sync timestamp}" on the dashboard.
```

✅ Correct (wrap in backticks so it's treated as inline code, not a JSX expression):

```markdown
Surface "data as of `{last successful sync timestamp}`" on the dashboard.
```

Or better, avoid literal `{}` placeholders in prose entirely — use `<placeholder>` (escaped) or plain wording instead.

### Links & Images

**Links:**

- Standard markdown: `[Text](path/to/file.md)`
- NO wikilinks: `~~[[wikilink]]~~`
- Use relative paths

**Images:**

- Store in `/docs/media/`
- Reference: `![alt](../media/image.png)`

### Mermaid Diagrams

```markdown
​```mermaid
graph TD
    A[Start] --> B[End]
​```
```

## Working with This Vault

### Content Organization

- **2900+ notes** across 400+ folders
- **Zettelkasten method:** Atomic notes with cross-linking
- **Media:** All images in `/docs/media/`
- **No number prefixes:** Semantic filenames only

### Common Workflows

**Add new note:**

```bash
/Applications/Obsidian.app/Contents/MacOS/Obsidian create path="folder/topic.md" content="# Topic\n\nContent" open vault="$VAULT"
```

**Find related notes:**

```bash
# Backlinks (incoming)
/Applications/Obsidian.app/Contents/MacOS/Obsidian backlinks path="file.md" vault="$VAULT"

# Outgoing links
/Applications/Obsidian.app/Contents/MacOS/Obsidian links path="file.md" vault="$VAULT"

# Search mentions
/Applications/Obsidian.app/Contents/MacOS/Obsidian search query="keyword" vault="$VAULT"
```

**Bulk operations:**

```bash
# For 100+ files, use direct tools then reload
# Example: grep + Edit for bulk replacements
/Applications/Obsidian.app/Contents/MacOS/Obsidian reload vault="$VAULT"
```

### Maintenance

**Check vault health:**

```bash
# Find orphans (no incoming links)
/Applications/Obsidian.app/Contents/MacOS/Obsidian orphans vault="$VAULT"

# Find broken links
/Applications/Obsidian.app/Contents/MacOS/Obsidian unresolved vault="$VAULT"

# Find dead-ends (no outgoing links)
/Applications/Obsidian.app/Contents/MacOS/Obsidian deadends vault="$VAULT"
```

## Integration with Docusaurus

**Build validation:**

- Broken links → build fails (`onBrokenLinks: 'throw'`)
- Invalid MDX → pre-commit hook catches
- Large files → pre-commit blocks

**Workflow:**

1. Use Obsidian CLI for structural changes
2. Preview: `npm start` (localhost:3000) in local clone
3. Validate: `npm run build` in local clone
4. Commit → auto-deploy to GitHub Pages

## Important Guidelines

- ✅ **Use semantic search** (Obsidian Hybrid Search MCP) to find content by concept, not just keywords
- ✅ **Prefer Obsidian CLI** for file operations
- ✅ **Use natural language slugs** independent of folder paths
- ✅ **No H1 headings** - title comes from frontmatter
- ✅ **Blank lines** between all content blocks
- ✅ **Code blocks** always specify language
- ✅ **Escape MDX** special chars: `<` `>` in backticks
- ❌ **NEVER update existing slugs** - breaks all links to that page
- ❌ **NEVER auto-commit** - require explicit user approval
- ❌ **No wikilinks** - standard markdown only
- ❌ **No folder-based slugs** - use natural language
- ❌ **NEVER reference the office folder** - no links, paths or "see private notes" pointers to `office/*` from any other note (it is private and excluded from the build, so links break the build and leak private paths). Never access `office/*` without explicit approval (sensitive data)

## External References

- **Full Obsidian CLI Reference:** [Obsidian](devops/ides/obsidian.md)
- **CLAUDE.md Hierarchy Guide:** [CLAUDE.md Best Practices](devops/ides/claude-md-best-practices.md)
- **Project Infrastructure:** [Root CLAUDE.md](CLAUDE.md)
