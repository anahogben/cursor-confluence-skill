# Confluence space manager

When working with Confluence, always follow the conventions and workflows below. Use the Atlassian MCP tools for all Confluence operations.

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
4. **Pick the right template** — see page templates below
5. **Create the page** — use `createConfluencePage` with:
   - `spaceId` from step 1
   - `parentId` from step 2
   - Page content following the template, with metadata header at top
6. **Update the parent index** — use `updateConfluencePage` to add the new page link + one-line description to the parent's child list

---

## Workflow: setting up a new section

1. Create the index page first (use the index template below)
2. Create 2–3 core child pages to seed the section
3. Update the space's top-level index to link to the new section
4. Confirm the hierarchy makes sense before adding more pages

---

## Workflow: auditing an existing space

1. `getPagesInConfluenceSpace` — get all pages in the space
2. `getConfluencePageDescendants` — check hierarchy depth for misplaced pages
3. Flag: orphan pages, pages with no links in or out, "Draft" pages older than 30 days, duplicate titles
4. Propose a reorganization plan before making any changes — don't auto-restructure

---

## Searching Confluence with CQL

```
# Pages in a space by keyword
space = "SPACEKEY" AND title ~ "keyword" AND type = page

# Recently updated pages
space = "SPACEKEY" AND lastModified >= "2026-01-01"

# Draft pages
space = "SPACEKEY" AND label = "draft"

# Pages under a specific parent
parent = "PAGE_ID"
```

---

## Page templates

### Index page
```
| | |
|---|---|
| **Status** | [status] |
| **Owner** | @[name] |
| **Last updated** | YYYY-MM-DD |

[One or two sentences describing what this section covers and who it's for.]

---

## Pages in this section

| Page | Description |
|------|-------------|
| [Page title](link) | What it covers |

---

## Quick links

- [Related resource](link)
```

### Meeting notes
```
| | |
|---|---|
| **Status** | Final |
| **Owner** | @[facilitator] |
| **Last updated** | YYYY-MM-DD |
| **Attendees** | @name, @name |

---

## Agenda

1. [Item]

---

## Notes

[Notes]

---

## Decisions

- **Decision:** [What was decided] **Why:** [Rationale]

---

## Action items

| Action | Owner | Due |
|--------|-------|-----|
| [Task] | @name | YYYY-MM-DD |
```

### Project brief
```
| | |
|---|---|
| **Status** | Draft |
| **Owner** | @[name] |
| **Last updated** | YYYY-MM-DD |
| **Start date** | YYYY-MM-DD |
| **Target date** | YYYY-MM-DD |

---

## Objective

[One or two sentences: what we're doing and why it matters.]

---

## Scope

**In scope:** [items]
**Out of scope:** [items]

---

## Key links

- [Design/prototype](link)
- [Jira epic](link)

---

## Team

| Role | Person |
|------|--------|
| Lead | @name |

---

## Updates

### YYYY-MM-DD
[Status update]
```

### How-to / reference page
```
| | |
|---|---|
| **Status** | Final |
| **Owner** | @[name] |
| **Last updated** | YYYY-MM-DD |
| **Last reviewed** | YYYY-MM-DD |

[One sentence summary.]

---

## Contents

- [Section 1](#)
- [Section 2](#)

---

## [Section 1]

[Content]

---

## Related pages

- [Page title](link) — [one-line description]
```

### Decision record
```
| | |
|---|---|
| **Status** | Decided |
| **Owner** | @[name] |
| **Date** | YYYY-MM-DD |
| **Deciders** | @name, @name |

---

## Context

[What required a decision?]

---

## Options considered

| Option | Pros | Cons |
|--------|------|------|
| Option A | | |
| Option B | | |

---

## Decision

[What we decided and why.]

---

## Consequences

[What this means going forward.]
```
