# Project Lessons Learned

<!--
This file compounds knowledge across sessions.
Append new learnings with date stamps at the END of the file.
Do not delete or modify old entries unless they're proven wrong.
-->

---

## How to Use This File

**Format for New Entries:**
```markdown
## YYYY-MM-DD: [Short lesson title]

**Context:** [What was happening when this was learned]

**What Happened:** [The situation or problem encountered]

**Lesson:** [The insight or principle extracted]

**Applied:** [How this lesson was applied or what changed]
```

**When to Add:**
- Discovered a gotcha or edge case
- Found a better way to do something
- Made a mistake and learned from it
- Identified a pattern worth reusing
- Solved a tricky problem with a novel approach

---

## 2026-03-13: Router Pattern Keeps CLAUDE.md Maintainable

**Context:** Setting up initial project scaffold with comprehensive documentation.

**What Happened:** Could have put all steering content inline in CLAUDE.md, but file would have exceeded 500 lines and become unwieldy.

**Lesson:** Using @-import pattern keeps the router file thin (<50 lines) while still loading all necessary context. Separation of concerns makes it easy to update individual documents without touching the router.

**Applied:** CLAUDE.md now only contains imports and a brief usage comment. All actual content lives in specialized files (product.md, tech.md, etc.). This pattern scales to projects with dozens of context files.

---

## 2026-03-13: Template Files Need Substance, Not Just Structure

**Context:** Creating scaffold generator that would be used by other projects.

**What Happened:** Initially considered creating files with just section headers (## Overview, ## Architecture, etc.) but realized that would leave users staring at blank sections wondering what to write.

**Lesson:** Template files should contain example content that demonstrates the expected format and level of detail. Better to provide a placeholder that can be edited than an empty section that must be filled from scratch.

**Applied:** Every template file includes:
- Example entries showing the expected format
- Explanatory comments about when/how to use each section
- Placeholder content that demonstrates best practices
- Anti-patterns or gotchas to avoid

This reduces cognitive load for new projects and ensures consistency.

---

## [Add your learnings below this line]
