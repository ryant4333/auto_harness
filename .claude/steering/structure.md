# Project Structure Steering Document

## Folder Conventions

### `.claude/` Directory
The single source of truth for project memory and steering. Never put application code here.

- **`steering/`** — Static project principles (product, tech, structure). Rarely changes after project setup.
- **`specs/`** — Requirements, design docs, tasks. Updated during planning phases.
- **`memory/`** — Dynamic session-to-session knowledge. Updated every session.
- **`commands/`** — Reusable slash commands encoding workflows (e.g., `/review-pr`, `/deploy`).
- **`skills/`** — Lazy-loaded domain knowledge docs (e.g., API patterns, common errors).
- **`agents/`** — Specialized subagent definitions for delegation.

### Application Code
Lives in project root or standard directories like `src/`, `lib/`, `tests/`, etc. Follow language/framework conventions.

## Naming Rules

### Files
- Use lowercase with hyphens: `architecture-decisions.md`
- Exception: `TASKS.md`, `CLAUDE.md` (all caps for visibility)
- Markdown for all documentation: `.md`
- Keep names descriptive: `requirements.md` not `reqs.md`

### Directories
- Lowercase, singular form: `spec/` not `specs/` (except where template specifies)
- No deep nesting: max 3 levels under `.claude/`
- Group by function: `memory/`, `steering/`, not by date or session

### Task IDs
- Format: `TASK-001`, `TASK-002` (zero-padded, sequential)
- Prefix helps global search: `grep "TASK-042" .`

## Where Things Go

### New Learnings
→ `memory/lessons.md` (append with date)

### Architecture Decisions
→ `memory/decisions.md` (ADR format)

### Session Handoff
→ `memory/status.md` (overwrite, not append)

### Requirements (Before Design)
→ `specs/requirements.md` (EARS format)

### Design (Before Implementation)
→ `specs/design.md` (diagrams, models, component breakdown)

### Atomic Work Items
→ `specs/tasks/TASKS.md` (each task = inputs, outputs, done-when)

### Reusable Workflows
→ `.claude/commands/` (as skills or scripts)

### Domain Knowledge
→ `.claude/skills/` (lazy-loaded when needed)

## Code Style Notes

### Markdown Conventions
- Use `##` for top-level sections (reserve `#` for file title)
- Include date stamps: `## 2026-03-13: Learned X`
- Use fenced code blocks with language tags: ` ```python `
- Add Mermaid diagrams for architecture: ` ```mermaid `

### Comments in Steering Docs
Use HTML comments for meta-notes that Claude should read but users might skip:
```markdown
<!-- This section requires human review before proceeding -->
```

### YAML Frontmatter
Optional, but useful for metadata:
```yaml
---
last_updated: 2026-03-13
status: draft
reviewer: @username
---
```

## Anti-Patterns to Avoid
- ❌ Putting code in CLAUDE.md or steering docs
- ❌ Session logs or chat transcripts in memory files
- ❌ Mixing requirements and design in one file
- ❌ Tasks without clear "done when" criteria
- ❌ Lessons without date stamps or context
