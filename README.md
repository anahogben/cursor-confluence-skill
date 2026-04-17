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

1. Clone or download this repo
2. Copy the `confluence-space-manager/` folder into `~/.cursor/skills/`:

```bash
cp -r confluence-space-manager ~/.cursor/skills/
```

3. Restart Cursor

That's it. Claude will now apply these conventions automatically when you ask it to work in Confluence.

## Set up the Atlassian MCP (if you haven't already)

If you need to add the Atlassian MCP to Cursor first, see the [Cursor MCP setup guide](https://autodesk.atlassian.net/wiki/x/VzmoL) on Confluence.

Or follow these steps:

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

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill instructions (what Cursor reads) |
| `templates.md` | Page content templates referenced by the skill |
| `README.md` | This file |
