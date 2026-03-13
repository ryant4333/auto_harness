# Product Steering Document

## Project Name
Ralph Harness

## Vision
A standardized Claude Code project structure that enables autonomous agentic workflows with session handoffs, human review gates, and compounding institutional memory. This template creates a foundation for long-running, multi-session development projects that maintain context and learn from experience.

## Goals
- Enable seamless session-to-session handoffs with zero context loss
- Enforce human review gates at critical decision points (requirements → design → implementation)
- Build institutional memory that compounds over time
- Support Ralph-style agentic loops with clear phase transitions
- Create reusable patterns for autonomous development workflows

## KPIs
- Session handoff success rate (can new loop pick up work without context loss?)
- Human review gate effectiveness (caught issues before implementation)
- Memory utilization (how often are lessons/decisions referenced in new sessions?)
- Task completion rate without human intervention
- Time from requirements to working implementation

## Constraints
- Must work within Claude Code's existing tool ecosystem
- File structure must be git-friendly (no binary artifacts in core docs)
- Memory files must remain human-readable and editable
- No external dependencies for core structure (pure filesystem + markdown)
- Total steering + memory context should stay under 50k tokens

## Out of Scope
- Runtime application code (this is scaffolding only)
- CI/CD pipeline definitions (project-specific)
- Deployment configurations
- Database schema migrations
- Test frameworks (project-specific)

## WHY This Exists
Traditional development projects lose context between sessions. Developers forget why decisions were made, repeat mistakes, and lack clear handoff mechanisms. This structure externalizes project memory into durable artifacts, enabling autonomous agents to build on prior work rather than starting fresh each time. It's the difference between a goldfish and an elephant — one with institutional memory compounds learning over time.
