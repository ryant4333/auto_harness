# Claude Code Project Configuration

<!--
This is a ROUTER FILE using the @-import pattern.
It loads steering docs (vision, tech, structure) and memory (status, lessons, decisions).
Keep this file thin — no inline content, only imports.
-->

## Steering Documents
@.claude/steering/product.md
@.claude/steering/tech.md
@.claude/steering/structure.md

## Project Memory
@.claude/memory/status.md
@.claude/memory/lessons.md
@.claude/memory/decisions.md

## Specifications (load as needed)
<!-- Uncomment when active:
@.claude/specs/requirements.md
@.claude/specs/design.md
@.claude/specs/tasks/TASKS.md
-->

---

**Usage Pattern:**
1. New session starts → reads status.md for context
2. Works on tasks → updates lessons.md, decisions.md, status.md
3. Session ends → next agent picks up from updated status.md

This enables compounding institutional memory across autonomous loops.
