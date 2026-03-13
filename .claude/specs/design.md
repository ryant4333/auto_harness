# Design Specification

<!--
⚠️ HUMAN REVIEW REQUIRED
This file must be reviewed and approved by a human before tasks are created.
Design defines HOW the system will meet requirements, not implementation details.
-->

---

**Status:** Draft
**Last Updated:** 2026-03-13
**Reviewer:** [Pending]
**Based on Requirements:** requirements.md v1.0

---

## System Overview

This project implements a Ralph-style agentic scaffold that enables autonomous development workflows with compounding institutional memory. The design uses a filesystem-based approach with markdown files to ensure human readability, git-friendliness, and zero external dependencies.

### Key Design Principles
1. **Separation of Concerns:** Steering (static) vs Memory (dynamic) vs Specs (evolving)
2. **Router Pattern:** Thin CLAUDE.md imports context on-demand
3. **Human-in-the-Loop:** Review gates at requirements → design → tasks
4. **Append-Only Learning:** lessons.md and decisions.md grow over time
5. **Handoff-First:** status.md enables seamless session transitions

---

## Component Breakdown

### CLAUDE.md (Router)
- **Purpose:** Single entry point for Claude Code context
- **Behavior:** Uses @-imports to load steering and memory files
- **Design Choice:** Keep under 50 lines; no inline content
- **Loads:** product.md, tech.md, structure.md, status.md, lessons.md, decisions.md

### Steering Layer
- **Components:** product.md, tech.md, structure.md
- **Immutability:** Changed rarely after project initialization
- **Purpose:** Define unchanging project principles

### Memory Layer
- **Components:** status.md, lessons.md, decisions.md
- **Mutability:** Updated every session
- **Purpose:** Compound learning across loops

### Specs Layer
- **Components:** requirements.md, design.md, tasks/TASKS.md
- **Workflow:** requirements → (review) → design → (review) → tasks
- **Purpose:** Capture project scope and work breakdown

---

## Data Models

### Task Entry
```yaml
ID: TASK-001
Description: Create initial project scaffolding
Inputs:
  - Template structure specification
  - Target directory path
Outputs:
  - .claude/ directory structure
  - All markdown template files
Done When:
  - All directories exist
  - All files contain starter content
  - Structure matches specification
Status: DONE
```

### Lesson Entry
```markdown
## 2026-03-13: Learned to avoid inline code in steering docs

**Context:** Initially put example code in tech.md, bloated the file.

**What Happened:** Steering doc became half documentation, half tutorial.

**Lesson:** Keep steering conceptual. Code examples belong in skills/ or actual project files.

**Applied:** Removed all code blocks from tech.md, referenced external examples instead.
```

### Decision Record (ADR)
```markdown
## ADR-001: Use Markdown for All Documentation

**Date:** 2026-03-13
**Status:** Accepted

**Context:** Need human-readable, git-friendly format for project memory.

**Decision:** Use markdown (.md) files exclusively for documentation.

**Consequences:**
- ✅ Human-readable without tooling
- ✅ Git diffs work perfectly
- ✅ Claude Code can read/write directly
- ❌ No structured validation (rely on templates)
- ❌ No type safety (manual enforcement)
```

---

## Sequence Diagrams

### Session Handoff Flow
```mermaid
sequenceDiagram
    participant Agent1
    participant status.md
    participant lessons.md
    participant Agent2

    Agent1->>status.md: Update current state, next steps
    Agent1->>lessons.md: Append new learnings
    Note over Agent1: Session ends

    Agent2->>status.md: Read to restore context
    Agent2->>lessons.md: Review recent learnings
    Agent2->>status.md: Continue work, update status
```

### Requirements → Design → Tasks Flow
```mermaid
graph LR
    A[Write Requirements] --> B{Human Review}
    B -->|Approved| C[Write Design]
    B -->|Rejected| A
    C --> D{Human Review}
    D -->|Approved| E[Create Tasks]
    D -->|Rejected| C
    E --> F[Implementation]
```

### Memory Compounding Loop
```mermaid
graph TD
    A[Start Session] --> B[Read status.md]
    B --> C[Read lessons.md]
    C --> D[Work on Tasks]
    D --> E{Learned Something?}
    E -->|Yes| F[Append to lessons.md]
    E -->|No| G[Update status.md]
    F --> G
    G --> H[End Session]
    H --> A
```

---

## Open Design Questions

**Q1:** Should we support YAML frontmatter in markdown files for metadata?
- Pros: Structured data, easy parsing
- Cons: Adds complexity, not strictly necessary
- Decision: Optional, use where helpful (status tracking)

**Q2:** How deep should task breakdown go?
- Current: Single TASKS.md file with all tasks
- Alternative: Per-feature task files
- Decision: Start simple (single file), split if > 50 tasks

**Q3:** Should skills/ and agents/ have standardized formats?
- Current: Empty directories, project-specific
- Alternative: Provide template structures
- Decision: Defer to per-project needs

---

## Review Checklist
- [ ] Design addresses all requirements from requirements.md
- [ ] No implementation details (file paths, functions)
- [ ] Diagrams clearly show component interactions
- [ ] Data models include all necessary fields
- [ ] Open questions are documented
- [ ] Human reviewer has approved this document
