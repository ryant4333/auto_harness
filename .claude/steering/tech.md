# Technical Steering Document

## Stack
- **Core Language:** [To be determined by project]
- **Framework:** [To be determined by project]
- **Build System:** [To be determined by project]
- **Testing:** [To be determined by project]
- **Documentation:** Markdown, Mermaid for diagrams
- **Project Structure:** Ralph-style agentic scaffold (this template)

## Architecture Decisions

### Filesystem-Based Memory
**Decision:** Use markdown files in `.claude/` directory for all project memory and steering.

**Rationale:**
- Human-readable and editable
- Git-friendly (diffable, mergeable)
- No external dependencies
- Claude Code can read/write directly
- Survives across sessions and system restarts

### Separation of Steering vs Memory
**Decision:** Split static steering docs (product, tech, structure) from dynamic memory (status, lessons, decisions).

**Rationale:**
- Steering = unchanging project principles
- Memory = evolving knowledge base
- Allows selective loading based on session needs
- Prevents steering docs from bloating with session logs

### Router Pattern (CLAUDE.md)
**Decision:** Use thin router file with @-imports rather than monolithic configuration.

**Rationale:**
- Keeps concerns separated
- Makes it easy to add/remove context
- Prevents CLAUDE.md from becoming unmanageable
- Follows DRY principle for shared knowledge

## Explicitly Avoided

### JSON or YAML Configuration Files
**Why:** Less human-readable, harder to edit without tooling, not optimized for Claude's markdown parsing.

### Database or External State
**Why:** Adds deployment complexity, breaks portability, requires runtime environment.

### Inline Code in Steering Docs
**Why:** Code belongs in project files, not documentation. Steering should guide, not implement.

### Session Logs or Transcripts
**Why:** Too noisy, doesn't extract signal from noise. Use lessons.md and decisions.md to capture insights, not raw logs.

## External Dependencies
None for the scaffold itself. Individual projects will add dependencies as needed based on their tech stack, which should be documented here once chosen.
