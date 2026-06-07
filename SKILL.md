---
name: memory-module-handoff
description: Prepare, enrich, register, and hand off software work in Memory Module using memories, task/work items, blocks, labels, cycles, epics/modules, comments, and saved views. Use when the user asks to organize project work in Memory Module, create self-sufficient software tasks, record all context and decisions, split bugs/features into tracked work items, preserve a complete execution handoff, or use Memory Module as the system of record for development projects.
---

# Memory Module Handoff

## Operating Rule

Memory Module is the system of record. Register every meaningful input, decision, artifact, task, risk, dependency, validation result, and handoff in Memory Module unless access is unavailable. Prefer MCP tools when present; use REST only when MCP is missing or incomplete. If neither is available, produce reviewable drafts and state what could not be registered.

## Workflow

1. Identify access path: Memory Module MCP tools first, then REST API with `X-API-Key`, then draft-only mode.
2. Discover the project/block before creating work. Inspect blocks, recent memories, existing tasks, states, labels, cycles, epics/modules, saved views, and related context memories. Do not ask for a project if the repository, user request, or existing records make the target clear.
3. Search for duplicates and related work. Use semantic memory search plus task listing by block, state, priority, cycle, epic/module, assignee, and due date.
4. Register a context memory for the request or investigation. Include user goal, repository/workspace, source references, assumptions, constraints, and what was discovered.
5. Convert the work into self-sufficient task/work items. Each task must include context, desired outcome, scope, non-goals, references, DoR, Definition of Done, validation plan, risks, and clean-session handoff prompt.
6. Attach structure from existing Memory Module conventions. Use the correct block, labels, priority, state, cycle, epic/module, parent task, assignees, tags, keywords, metadata, and comments.
7. Create separate tasks only for independently ownable deliverables, blocker bugs, risky migrations, user-visible regressions, security/privacy issues, or work with distinct validation/release paths. Avoid microtasks.
8. Register supporting memories for important details that should remain searchable but should not bloat a task body: architecture notes, research summaries, code findings, session summaries, rejected options, QA notes, and open questions.
9. Use comments to append investigation updates, validation results, blockers, and final handoff notes to existing tasks/memories.
10. Before finalizing, present the created or proposed records: block, task identifiers, labels, state, priority, cycle, epic/module, key memories/comments, DoR, DoD, validation plan, and clean-session handoff.

## Required Task Fields

Use `references/task-frame.md` for the full structure.

Every task/work item must include:

- Title
- Block/project
- State, priority, labels/tags, and optional assignees
- Cycle and epic/module when relevant
- Context and problem
- Desired outcome
- Scope and non-goals
- Relevant references
- DoR
- Definition of Done
- Validation plan
- Risks and open questions
- Clean-session handoff prompt

## Discovery Guidance

Use available Memory Module records before asking the user:

- Blocks/projects and their keys
- Existing task states and state groups
- Labels and tag naming conventions
- Active/upcoming cycles
- Epics/modules and their current status
- Existing tasks for the same feature, bug, file path, customer problem, or keyword cluster
- Related memories, comments, saved views, source ingestions, docs, plans, PRs, issues, and local files

If multiple blocks are plausible, present the top candidates with evidence and ask one short clarification before writing records.

## Tooling

Read `references/api-and-data-model.md` when you need Memory Module-specific fields, endpoints, MCP tool names, REST payloads, or data model constraints.

Preferred MCP tools include:

- Memories: `store_memory`, `search_memories`, `list_memories`, `get_memory`, `update_memory`, `add_memory_comment`
- Tasks: `create_task`, `list_tasks`, `get_task`, `update_task`, `delete_task`
- Cycles: `list_cycles`, `create_cycle`, `get_cycle`, `update_cycle`, `list_cycle_tasks`, `add_tasks_to_cycle`, `remove_task_from_cycle`
- Epics/modules: `list_epics`, `create_epic`, `get_epic`, `update_epic`, `list_epic_tasks`, `add_tasks_to_epic`, `remove_task_from_epic`, `list_task_epics`
- Config/source context when relevant: `list_dimensions`, `register_dimensions`, `ingest_source`, `get_job_status`

## Task Quality Rules

- Titles must describe actionable outcomes.
- Prefer one parent task with a checklist-style body when work is tightly coupled.
- Split tasks when ownership, risk, validation, release timing, or dependencies differ.
- Include enough repository/file/API context that a new engineer can begin immediately.
- Convert assumptions into explicit open questions or constraints.
- Keep task language in the user's language unless project records clearly use another language.
- Do not hide critical context in chat. Put it in a memory, task body, or comment.
- Do not create labels, states, cycles, or epics unless discovery shows they are missing and creation is appropriate.

## Registration Standard

For meaningful work, create or update at least these records:

1. A context memory summarizing the request and investigation.
2. One or more task/work items for actionable deliverables.
3. Comments on tasks/memories for updates, blockers, validation, and final handoff.
4. Supporting memories for decisions, research, specs, or QA notes that should remain searchable.

## Final Response Standard

Report only high-signal results:

- What was registered in Memory Module.
- Task identifiers or draft titles.
- Block/project used.
- Any records that could not be created and why.
- Immediate next steps or open questions.

Never claim registration happened unless the tool/API call succeeded.
