# Requirements Specification

<!--
⚠️ HUMAN REVIEW REQUIRED
This file must be reviewed and approved by a human before design.md is written.
Requirements define WHAT the system must do, not HOW it does it.
-->

---

**Status:** Draft
**Last Updated:** 2026-03-13
**Reviewer:** [Pending]

---

## Requirements Format

This document uses the EARS (Easy Approach to Requirements Syntax) methodology:
- **Ubiquitous:** The system shall...
- **Event-driven:** When [trigger], the system shall...
- **Unwanted behaviour:** If [condition], then the system shall...
- **State-driven:** While [state], the system shall...
- **Optional:** Where [feature enabled], the system shall...

---

## Ubiquitous Requirements
(Things the system must always do)

**REQ-U-001:** The system shall persist all project memory across sessions using markdown files.

**REQ-U-002:** The system shall maintain separation between steering documents (static) and memory documents (dynamic).

**REQ-U-003:** The system shall provide a router file (CLAUDE.md) that imports all necessary context.

---

## Event-Driven Requirements
(Triggered by specific events)

**REQ-E-001:** When a new session begins, the system shall load `status.md` to restore context.

**REQ-E-002:** When a session ends, the system shall update `status.md` with current state and next steps.

**REQ-E-003:** When a new lesson is learned, the system shall append it to `lessons.md` with a timestamp.

**REQ-E-004:** When an architectural decision is made, the system shall record it in `decisions.md` using ADR format.

---

## Unwanted Behaviour Requirements
(Error handling and constraints)

**REQ-UB-001:** If requirements are not reviewed by a human, then the system shall not proceed to design phase.

**REQ-UB-002:** If design is not reviewed by a human, then the system shall not proceed to task creation.

**REQ-UB-003:** If a task lacks "done when" criteria, then the system shall reject it as incomplete.

---

## State-Driven Requirements
(Conditional on system state)

**REQ-S-001:** While in requirements phase, the system shall focus on WHAT, not HOW.

**REQ-S-002:** While in design phase, the system shall create architecture diagrams and data models.

**REQ-S-003:** While in implementation phase, the system shall reference tasks from TASKS.md.

---

## Optional Requirements
(Feature flags or conditional features)

**REQ-O-001:** Where subagents are available, the system shall delegate specialized work to appropriate agents.

**REQ-O-002:** Where slash commands are defined, the system shall enable workflow automation.

**REQ-O-003:** Where skills are loaded, the system shall reference domain-specific knowledge.

---

## Review Checklist
- [ ] All requirements use EARS syntax
- [ ] Requirements are testable/verifiable
- [ ] Requirements focus on WHAT, not HOW
- [ ] No implementation details leaked into requirements
- [ ] Human reviewer has approved this document
