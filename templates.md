# Page templates

Use these as the starting structure for each page type. Always include the metadata header at the top.

---

## Index page

Use for: space home pages, section landing pages, project hubs.

```markdown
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
| [Page title](link) | What it covers |

---

## Quick links

- [Related resource](link)
- [Related resource](link)
```

---

## Meeting notes

Use for: syncs, reviews, stakeholder check-ins, retrospectives.

```markdown
| | |
|---|---|
| **Status** | Final |
| **Owner** | @[facilitator] |
| **Last updated** | YYYY-MM-DD |
| **Attendees** | @name, @name, @name |

---

## Agenda

1. [Item]
2. [Item]
3. [Item]

---

## Notes

[Notes by agenda item or as a running log]

---

## Decisions

- **Decision:** [What was decided]
  **Why:** [Brief rationale]

---

## Action items

| Action | Owner | Due |
|--------|-------|-----|
| [Task] | @name | YYYY-MM-DD |
| [Task] | @name | YYYY-MM-DD |
```

---

## Project brief

Use for: new initiatives, hackathon projects, feature work, content strategy proposals.

```markdown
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

**In scope:**
- [Item]
- [Item]

**Out of scope:**
- [Item]

---

## Key links

- [Design/prototype](link)
- [Jira epic](link)
- [Related doc](link)

---

## Team

| Role | Person |
|------|--------|
| Lead | @name |
| Engineer | @name |
| Designer | @name |

---

## Updates

### YYYY-MM-DD
[Status update]
```

---

## How-to / reference page

Use for: guides, process docs, onboarding pages, technical references.

```markdown
| | |
|---|---|
| **Status** | Final |
| **Owner** | @[name] |
| **Last updated** | YYYY-MM-DD |
| **Last reviewed** | YYYY-MM-DD |

[One sentence summary of what this page helps you do.]

---

## Contents

- [Section 1](#)
- [Section 2](#)
- [Section 3](#)

---

## [Section 1]

[Content]

---

## [Section 2]

[Content]

---

## Related pages

- [Page title](link) — [one-line description]
- [Page title](link) — [one-line description]
```

---

## Decision record

Use for: architecture decisions, content strategy calls, tool or process choices worth documenting.

```markdown
| | |
|---|---|
| **Status** | Decided |
| **Owner** | @[name] |
| **Date** | YYYY-MM-DD |
| **Deciders** | @name, @name |

---

## Context

[What was the situation that required a decision?]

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

[What this means going forward — what gets easier, what gets harder, what we're committing to.]
```
