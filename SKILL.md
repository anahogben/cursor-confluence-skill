---
name: confluence-space-manager
description: Create and manage Confluence spaces and pages using the Atlassian MCP. Follows a consistent set of conventions: parent/child hierarchy, sentence-case naming, metadata headers, reusable page templates, TOC index pages, and cross-linking. Use when the user asks to create a Confluence page, update a space, organize pages, set up a new section, or manage Confluence content. Also trigger on "add a page for", "create a Confluence page", "update the space", "set up a section in Confluence", or any request to organize or document something in Confluence.
---

# Confluence space manager

## Before anything else: get your cloud ID

Run `getAccessibleAtlassianResources` first. The `cloudId` in the response is required for every subsequent MCP call. Store it for the session.

---

## Core conventions

These apply to every page you create or update.

### Naming
- Sentence case always — never title case
- Format: `[Area or project] — [page purpose]`
- Meeting notes: `YYYY-MM-DD [meeting type]` (e.g. `2026-04-17 team sync`)
- No abbreviations in page titles unless they're established team terms

### Hierarchy
- Every page lives under a logical parent — never create orphan pages
- Section structure: **index page → topic pages → detail/sub-pages**
- Max 3 levels deep unless there's a strong reason to go deeper
- If you're creating more than 2 pages in the same area, create a parent index page first

### Metadata header
Put this table at the top of every page (below the page title, above the intro):

```
| | |
|---|---|
| **Status** | Draft |
| **Owner** | @[name] |
| **Last updated** | YYYY-MM-DD |
```

Status options: `Draft` / `In review` / `Final` / `Archived`

### Cross-linking
- Every new page should link to at least one related page
- Every parent/index page must list its children with a one-line description
- If a page references a decision, link to the page where that decision was made

---

## Workflow: creating a new page

1. **Find the space** — use `getConfluenceSpaces` to confirm the space key
2. **Find the parent** — use `searchConfluenceUsingCql` with `space = "[KEY]" AND title ~ "[topic]"` to find where this page belongs
3. **Check for duplicates** — search before creating; if a similar page exists, update it instead
4. **Pick the right template** — see [templates.md](templates.md)
5. **Create the page** — use `createConfluencePage` with:
   - `spaceId` from step 1
   - `parentId` from step 2
   - Page content following the template, with metadata header at top
6. **Update the parent index** — use `updateConfluencePage` to add the new page link + one-line description to the parent's child list

---

## Workflow: setting up a new section

Use this when creating a new topic area (a project, a workstream, a team area) from scratch.

1. Create the index page first (use the index template)
2. Create 2–3 core child pages to seed the section (use appropriate templates)
3. Update the space's top-level index to link to the new section
4. Confirm the hierarchy makes sense before adding more pages

---

## Workflow: auditing an existing space

When a user asks you to review or clean up a space:

1. `getPagesInConfluenceSpace` — get all pages in the space
2. `getConfluencePageDescendants` — check hierarchy depth for any pages that seem too deep or misplaced
3. Flag: orphan pages (no parent), pages with no links in or out, pages with "Draft" status older than 30 days, duplicate titles
4. Propose a reorganization plan before making any changes — don't auto-restructure

---

## Searching Confluence with CQL

Useful patterns:

```
# Find pages in a space by keyword
space = "SPACEKEY" AND title ~ "keyword" AND type = page

# Find recently updated pages
space = "SPACEKEY" AND lastModified >= "2026-01-01"

# Find draft pages
space = "SPACEKEY" AND label = "draft"

# Find pages under a specific parent
parent = "PAGE_ID"
```

---

## Additional resources

- Page templates and content patterns: [templates.md](templates.md)
