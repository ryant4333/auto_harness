# Project Tasks

**Format:** Each task must include ID, Description, Inputs, Outputs, Done When criteria, and Status.

**Status Values:**
- `TODO` — Not yet started
- `IN_PROGRESS` — Currently being worked on
- `BLOCKED` — Cannot proceed (document blocker)
- `DONE` — Completed and verified

---

## TASK-001: Create Project Scaffolding

**Description:** Generate the complete Ralph-style project structure with all directories and template files.

**Inputs:**
- Scaffold specification document
- Target directory: `ralph_harness/`
- Template content for each file

**Outputs:**
- `.claude/` directory with all subdirectories
- CLAUDE.md router file
- All steering documents (product.md, tech.md, structure.md)
- All memory documents (status.md, lessons.md, decisions.md)
- All spec documents (requirements.md, design.md, tasks/TASKS.md)
- Empty directories: commands/, skills/, agents/ (with .gitkeep files)

**Done When:**
- All directories exist in correct hierarchy
- All files contain meaningful starter content (not just headers)
- Structure matches specification exactly
- Can run `tree .claude/` and see complete structure
- CLAUDE.md successfully imports all steering and memory files

**Status:** IN_PROGRESS

---

## TASK-002: Validate Template Content

**Description:** Review all generated template files to ensure they contain useful starter content and follow documented patterns.

**Inputs:**
- All files created by TASK-001
- Steering document structure.md (for conventions)

**Outputs:**
- Verification checklist
- Any corrections to template content

**Done When:**
- Each file has substantive content (not empty headers)
- EARS requirements format is correctly demonstrated
- ADR format in decisions.md is correct
- Task format in TASKS.md matches this file's structure
- Mermaid diagrams in design.md are valid
- All files follow markdown conventions from structure.md

**Status:** TODO

---

## TASK-003: Initialize Git Repository

**Description:** Set up git repository with appropriate .gitignore and initial commit of scaffold.

**Inputs:**
- Completed project scaffold (TASK-001, TASK-002)
- Standard .gitignore patterns for documentation projects

**Outputs:**
- Initialized git repository
- .gitignore file
- Initial commit with scaffold structure

**Done When:**
- `git init` completed
- .gitignore excludes OS files, editor configs, but includes all .claude/ content
- Initial commit includes all scaffold files
- Empty directories (commands/, skills/, agents/) are tracked via .gitkeep
- `git log` shows initial commit with descriptive message

**Status:** TODO

---

## Example Task Template (Delete After Use)

**Description:** [One sentence: what needs to be done]

**Inputs:**
- [What information, files, or prior tasks are needed]
- [Be specific: file paths, data sources, dependencies]

**Outputs:**
- [What artifacts will be created or modified]
- [List all deliverables]

**Done When:**
- [Concrete acceptance criteria]
- [Must be verifiable/testable]
- [Use bullet points for clarity]
- [Include "can do X" tests where applicable]

**Status:** TODO

---

## Task Management Notes

- Assign sequential IDs: TASK-001, TASK-002, etc.
- Keep tasks atomic (1-4 hours of work max)
- If a task takes longer, break it down into subtasks
- Update status in real-time as work progresses
- Reference task IDs in commits: `git commit -m "Complete TASK-003: Initialize repo"`
- When blocked, document blocker and consider creating unblock task
