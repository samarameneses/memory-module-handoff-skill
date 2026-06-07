# Memory Module API and Data Model Reference

Use this reference only when Memory Module-specific fields, tools, or REST payloads are needed.

## Access

Preferred path: Memory Module MCP tools. Fallback: REST API with `X-API-Key` or `Authorization: Bearer <api-key>` depending on client. If neither is available, produce exact drafts/payloads.

Default local REST API URL in the dashboard client is `http://localhost:8082`; project docs also mention backend port `8080`. Check local env before assuming.

## Core Concepts

- Block = project/workspace scope for memories and tasks.
- Memory = searchable note enriched by A-Mem. Use for context, decisions, investigations, specs, QA notes, and handoffs.
- Task/work item = memory with `is_task=true`; task fields live on the memory row.
- Cycle = sprint/timebox. A work item can belong to at most one cycle.
- Module = epic. A work item can belong to multiple modules.
- Label = colored project/tenant tag attached to work items.
- State = available per-block workflow state. The task stores state as text.
- Saved view = persisted work-items filters/display config.

## Task Fields

Valid task states:

- `backlog`
- `todo`
- `in_progress`
- `done`
- `cancelled`

The custom states API exposes display states grouped as `backlog`, `unstarted`, `started`, `completed`, `cancelled`; default display states are Backlog, Todo, In Progress, Done, Cancelled.

Valid priorities:

- `none`
- `low`
- `medium`
- `high`
- `urgent`

Mutable task/memory fields:

- `title`
- `content`
- `tags`
- `keywords`
- `context`
- `metadata`
- `is_task`
- `state`
- `priority`
- `start_date`
- `due_date`
- `estimate`
- `parent_id`
- `assignees`
- `cycle_id` via task MCP or `/v1/memories/{id}/cycle`
- labels via `/v1/memories/{id}/labels`
- modules via epic/module tools or module REST routes

Immutable memory fields include `id`, `tenant_id`, `block_id`, `identifier`, `created_at`, `completed_at`, `embedding`, `embedding_model`, and `links`.

State transition rule: setting state to `done` sets `completed_at`; moving away from `done` clears it.

## MCP Tools

Memory tools:

- `store_memory(content, block_id?, metadata?, user_id?, agent_id?, timestamp?, engine?, title?, tags?, keywords?, context?, is_task?, state?, priority?, start_date?, due_date?, estimate?, parent_id?, assignees?)`
- `search_memories(query, block_id?, top_k?, filters?, is_task?, state?, priority?, assignee?, parent_id?, due_before?, cycle_id?, module_id?)`
- `list_memories(block_id?, limit?, offset?, filters?, is_task?, state?, priority?, assignee?, parent_id?, due_before?, cycle_id?, module_id?, sort?)`
- `get_memory(id)`
- `update_memory(id, title?, content?, keywords?, tags?, context?, metadata?, is_task?, state?, priority?, start_date?, due_date?, estimate?, parent_id?, assignees?)`
- `add_memory_comment(memory_id, body, agent_id?)`

Task tools:

- `create_task(title, content?, block_id?, state?, priority?, start_date?, due_date?, estimate?, parent_id?, assignees?, tags?, keywords?, context?, metadata?, cycle_id?, module_ids?)`
- `list_tasks(block_id?, state?, priority?, assignee?, parent_id?, due_before?, cycle_id?, module_id?, sort?, limit?, offset?)`
- `get_task(id)`
- `update_task(id, title?, content?, keywords?, tags?, context?, metadata?, state?, priority?, start_date?, due_date?, estimate?, parent_id?, assignees?, cycle_id?, module_ids?)`
- `delete_task(id)`

Cycle tools:

- `list_cycles(block_id?)`
- `create_cycle(name, description?, block_id?, start_date?, end_date?, work_item_ids?)`
- `get_cycle(id)`
- `update_cycle(id, name?, description?, start_date?, end_date?)`
- `delete_cycle(id)`
- `list_cycle_tasks(cycle_id)`
- `add_tasks_to_cycle(cycle_id, task_ids)`
- `remove_task_from_cycle(task_id, cycle_id?)`

Epic/module tools:

- `list_epics(block_id?)`
- `create_epic(name, description?, block_id?, status?, lead?, members?, start_date?, end_date?, work_item_ids?)`
- `get_epic(id)`
- `update_epic(id, name?, description?, status?, lead?, members?, start_date?, end_date?)`
- `delete_epic(id)`
- `list_epic_tasks(epic_id)`
- `add_tasks_to_epic(epic_id, task_ids)`
- `remove_task_from_epic(epic_id, task_id)`
- `list_task_epics(task_id)`

## REST Routes

Memory and task routes:

- `POST /v1/memories` creates a memory.
- `GET /v1/memories/search` searches semantically.
- `GET /v1/memories` lists memories. Filters include `block_id`, `is_task`, `state`, `priority`, `assignee`, `parent_id`, `due_before`, `cycle_id`, `module_id`, `sort`, `limit`, `offset`.
- `GET /v1/memories/{id}` gets a memory/task.
- `PATCH /v1/memories/{id}` updates mutable fields and can promote a memory with `is_task=true`.
- `DELETE /v1/memories/{id}` deletes a memory/task.
- `POST /v1/memories/{id}/comments`, `GET /v1/memories/{id}/comments`, `PATCH /v1/memories/{id}/comments/{commentId}`, `DELETE /v1/memories/{id}/comments/{commentId}` manage comments.

Blocks:

- `GET /v1/blocks`
- `POST /v1/blocks`
- `GET /v1/blocks/{id}`
- `PATCH /v1/blocks/{id}`
- `POST /v1/blocks/{id}/archive`
- `POST /v1/blocks/{id}/restore`

Labels:

- `GET /v1/labels?block_id=<id>`
- `POST /v1/labels`
- `DELETE /v1/labels/{id}`
- `PUT /v1/memories/{id}/labels` with `{ "label_ids": ["..."] }`

Cycles:

- `GET /v1/cycles?block_id=<id>`
- `POST /v1/cycles`
- `GET /v1/cycles/{id}`
- `PATCH /v1/cycles/{id}`
- `DELETE /v1/cycles/{id}`
- `GET /v1/cycles/{id}/work-items`
- `PUT /v1/memories/{id}/cycle` with `{ "cycle_id": "<uuid>" }` or `{ "cycle_id": null }`

States:

- `GET /v1/states?block_id=<id>`
- `POST /v1/states`
- `PATCH /v1/states/{id}`
- `DELETE /v1/states/{id}`
- `PUT /v1/states/reorder`

Modules/epics:

- `GET /v1/modules?block_id=<id>`
- `POST /v1/modules`
- `GET /v1/modules/{id}`
- `PATCH /v1/modules/{id}`
- `DELETE /v1/modules/{id}`
- `GET /v1/modules/{id}/work-items`
- `POST /v1/modules/{id}/work-items` with `{ "note_id": "<task-id>" }`
- `DELETE /v1/modules/{id}/work-items/{noteId}`
- `GET /v1/memories/{id}/modules`

Saved views:

- `GET /v1/views?block_id=<id>`
- `POST /v1/views`
- `GET /v1/views/{id}`
- `PATCH /v1/views/{id}`
- `DELETE /v1/views/{id}`

## REST Payload Patterns

Create a task via REST:

```json
{
  "content": "Task body or title",
  "block_id": "<block-id>"
}
```

Then promote/update:

```json
{
  "is_task": true,
  "title": "Implement user-visible outcome",
  "content": "Full task frame body",
  "state": "backlog",
  "priority": "high",
  "tags": ["bug", "frontend"],
  "keywords": ["dashboard", "work-items"],
  "metadata": {
    "source": "codex-handoff",
    "repo": "memory-module"
  },
  "assignees": []
}
```

Create an epic:

```json
{
  "name": "Epic name",
  "description": "What this epic groups and why",
  "block_id": "<block-id>",
  "status": "planned",
  "lead": "",
  "members": [],
  "start_date": null,
  "end_date": null
}
```

Create a cycle:

```json
{
  "name": "Sprint / cycle name",
  "description": "Timeboxed goal",
  "block_id": "<block-id>",
  "start_date": "2026-06-01T00:00:00Z",
  "end_date": "2026-06-14T00:00:00Z"
}
```

## Metadata Suggestions

Use metadata to make records searchable and auditable:

- `source`: `codex-handoff`
- `repo`: repository name
- `branch`: current branch when relevant
- `request_id` or `session_id` when available
- `artifact_type`: `context`, `decision`, `task-handoff`, `qa`, `risk`, `research`
- `feature`: feature area
- `files`: comma-separated key files when compact enough
- `status`: `draft`, `created`, `blocked`, `validated`

## Important Limitations

- MCP may not expose every REST feature, especially block/label/state/saved-view management. Use REST fallback when needed.
- Task state validation in domain entities accepts `backlog`, `todo`, `in_progress`, `done`, `cancelled`. Avoid custom display-state names unless the API version confirms they are accepted for task `state`.
- PATCH updates embedding text in PostgreSQL but Qdrant vector payload may remain stale until a re-embed pass.
- Deleting a cycle clears task cycle assignment. Deleting a module removes memberships. Deleting a label removes label attachments.
