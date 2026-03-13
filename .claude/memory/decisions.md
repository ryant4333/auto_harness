# Architectural Decision Log

<!--
This file records WHY decisions were made, not WHAT was implemented.
Use ADR (Architecture Decision Record) format.
Each decision is immutable once marked "Accepted" — supersede with new ADRs, don't edit.
-->

---

## ADR Format

```markdown
## ADR-XXX: [Decision Title]

**Date:** YYYY-MM-DD
**Status:** [Proposed | Accepted | Deprecated | Superseded by ADR-YYY]

**Context:**
[The situation and forces at play. What constraints, requirements, or problems led to this decision?]

**Decision:**
[The choice that was made. Be specific and concrete.]

**Consequences:**
✅ Positive outcomes
❌ Negative tradeoffs
🤔 Risks or uncertainties
```

---

## ADR-001: Use Filesystem-Based Memory Instead of Database

**Date:** 2026-03-13
**Status:** Accepted

**Context:**
Need persistent memory across Claude Code sessions. Options considered:
1. SQLite database
2. JSON/YAML config files
3. Markdown files in `.claude/` directory

Requirements:
- Human-readable and editable
- Git-friendly (diffable, mergeable)
- No external runtime dependencies
- Claude Code can read/write directly
- Survives across sessions

**Decision:**
Use markdown files in `.claude/` directory structure for all project memory and steering.

**Consequences:**
- ✅ Human-readable without any tooling
- ✅ Perfect git integration (diffs, merges, history)
- ✅ Zero deployment complexity
- ✅ Works offline, no services needed
- ✅ Claude Code native support via Read/Write tools
- ❌ No schema validation (rely on templates and conventions)
- ❌ No query language (use grep/ripgrep)
- ❌ Manual consistency enforcement
- 🤔 Could become slow with 1000+ entries (unlikely in practice)

---

## ADR-002: Separate Steering (Static) from Memory (Dynamic)

**Date:** 2026-03-13
**Status:** Accepted

**Context:**
Initial design had all context in a single `PROJECT.md` file. As project evolved:
- Some content never changed (vision, tech stack)
- Other content updated every session (status, lessons)
- Mixed updates made git diffs noisy
- Hard to know what was current vs historical

**Decision:**
Split into two categories:
- **Steering** (`steering/`): Static project principles (product, tech, structure)
- **Memory** (`memory/`): Dynamic session-to-session knowledge (status, lessons, decisions)

**Consequences:**
- ✅ Clear separation of concerns
- ✅ Cleaner git diffs (memory changes don't pollute steering)
- ✅ Easy to load selectively (only need status for quick checks)
- ✅ Steering docs remain stable reference material
- ❌ Slightly more files to manage
- ❌ Need to decide where new content belongs
- 🤔 Specs layer adds third category (requirements, design, tasks) — acceptable complexity

---

## ADR-003: Human Review Gates at Requirements and Design Phases

**Date:** 2026-03-13
**Status:** Accepted

**Context:**
Autonomous agentic loops can implement solutions quickly, but:
- May misinterpret requirements
- Could choose suboptimal architectures
- Might miss stakeholder concerns
- Expensive to rework after implementation

Traditional waterfall is too rigid, but zero review is too risky.

**Decision:**
Require human review and approval at two gates:
1. Requirements → Design (verify WHAT is correct)
2. Design → Tasks (verify HOW is sound)

Implementation (tasks → code) can proceed autonomously.

**Consequences:**
- ✅ Catches misunderstandings early (cheap to fix)
- ✅ Human judgement on architecture decisions
- ✅ Stakeholder alignment before expensive implementation
- ✅ Still allows autonomous execution once design is approved
- ❌ Introduces latency (human is bottleneck)
- ❌ Requires discipline to actually enforce gates
- 🤔 May need lighter-weight review for small changes (defer to project discretion)

---

## [Add new decisions below this line — do not edit entries above]
