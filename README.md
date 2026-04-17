# Confluence space manager — Cursor skill

A Cursor agent skill that uses the Atlassian MCP to create and manage Confluence spaces and pages with consistent conventions.

## What it does

When you drop this skill into Cursor, Claude will automatically follow these conventions whenever you ask it to work with Confluence:

- **Hierarchy** — pages always live under a logical parent; section index pages come first
- **Naming** — sentence case, consistent format: `[Area] — [purpose]`
- **Metadata headers** — every page gets a status, owner, and last-updated table at the top
- **Templates** — meeting notes, project briefs, how-to pages, decision records, and index pages
- **Cross-linking** — new pages link out; parent index pages always include the new child
- **Duplicate checking** — searches before creating; updates instead of duplicating

## Requirements

- [Cursor](https://cursor.com/) with agent mode enabled
- The Atlassian MCP configured in Cursor (see setup below)

## Install the skill

### Cursor

1. Clone this repo directly into your Cursor skills folder:

```bash
git clone https://github.com/anahogben/cursor-confluence-skill ~/.cursor/skills/confluence-space-manager
```

2. Restart Cursor

Claude will now apply these conventions automatically when you ask it to work in Confluence.

### Claude Code

1. Clone this repo:

```bash
git clone https://github.com/anahogben/cursor-confluence-skill
```

2. Copy `CLAUDE.md` to your global Claude Code instructions:

```bash
cp cursor-confluence-skill/CLAUDE.md ~/.claude/CLAUDE.md
```

Or if you already have a `~/.claude/CLAUDE.md`, append the contents manually.

3. Add the Atlassian MCP to Claude Code:

```bash
claude mcp add --transport http Atlassian-MCP-Server https://mcp.atlassian.com/v1/mcp
```

## Set up the Atlassian MCP in Cursor (if you haven't already)

See the [Cursor MCP setup guide](https://autodesk.atlassian.net/wiki/x/VzmoL) on Confluence, or follow these steps:

1. Open Cursor Settings (**Cmd+,** on Mac, **Ctrl+,** on Windows)
2. Go to **Tools & MCP**
3. Click **Add new MCP server** and enter:
   - **Name:** `Atlassian-MCP-Server`
   - **Type:** `streamableHttp`
   - **URL:** `https://mcp.atlassian.com/v1/mcp`
4. Restart Cursor
5. The first time Claude uses it, you'll be prompted to sign in with your Autodesk account

## How to use it

Just ask Claude naturally:

> "Create a project brief for the Ground Truth hackathon project in our Confluence space"

> "Set up a new section in the APS content space for API landing pages"

> "Add meeting notes from today's sync to the content team space"

> "Audit the current hierarchy in my space and flag anything that needs cleaning up"

Claude will use the Atlassian MCP to look up the right space, find the right parent, check for duplicates, apply the right template, and update the parent index page automatically.

## Included templates

- **Index page** — space home pages, section landing pages, project hubs
- **Meeting notes** — syncs, reviews, retrospectives
- **Project brief** — initiatives, features, proposals
- **How-to / reference** — guides, onboarding, technical references
- **Decision record** — architecture, strategy, tool or process decisions

## Files

| File | Use with | Purpose |
|------|----------|---------|
| `SKILL.md` | Cursor | Main skill instructions — Cursor reads this automatically from `~/.cursor/skills/` |
| `CLAUDE.md` | Claude Code | Same conventions, self-contained with templates inline — copy to `~/.claude/CLAUDE.md` |
| `templates.md` | Cursor | Page content templates referenced by `SKILL.md` |
| `README.md` | — | This file |
