# Task and Handoff Frame

Use this frame for Memory Module task bodies, context memories, and final handoff comments.

## Task Body Template

```markdown
# <Actionable task title>

## Context
<What triggered this work, who needs it, repository/workspace context, and why now.>

## Problem
<Current failure, gap, opportunity, or user-visible issue.>

## Desired Outcome
<Observable result expected when this task is complete.>

## Scope
- <Included work item>
- <Included work item>

## Non-Goals
- <Explicitly excluded work>

## References
- <Memory IDs, existing task IDs, files, docs, PRs, issues, URLs, artifacts, commands, screenshots, or logs>

## Implementation Notes
- <Known architecture, APIs, code paths, migration concerns, UI behavior, or constraints>

## Definition of Ready
- <Required context exists>
- <Owner/block/project is clear>
- <Dependencies or open questions are resolved or explicitly accepted>

## Definition of Done
- <Behavior implemented or decision delivered>
- <Relevant records updated in Memory Module>
- <Tests or validation completed>
- <Docs/API/schema updates completed when applicable>
- <No known blocker remains>

## Validation Plan
- <Automated command, manual QA, API request, screenshot, data check, or review step>

## Risks
- <Risk and mitigation>

## Open Questions
- <Question or "None">

## Clean-Session Handoff Prompt
Use $memory-module-handoff. Continue task `<identifier or title>` in Memory Module block `<block/project>`. Start by reading Memory Module records: `<task id>`, `<context memory id>`, and related references. Goal: <desired outcome>. Boundaries: <scope/non-goals>. Validate with: <commands/manual QA>. Update Memory Module with progress, blockers, validation results, and final handoff.
```

## Context Memory Template

```markdown
# Context: <request / feature / investigation>

## User Goal
<What the user asked for.>

## Repository / Workspace
<Repo, branch, block/project, environment, local paths.>

## Discovery
- <Existing memories/tasks/cycles/epics/labels found>
- <Relevant files/docs/API routes inspected>
- <Duplicate or related work>

## Decisions
- <Decision and reason>

## Constraints
- <Technical, product, deadline, security, privacy, or process constraints>

## Records Created / Updated
- <Task IDs, memory IDs, comments, epics, cycles, labels>

## Next Handoff
<What a new session should read and do first.>
```

## Progress Comment Template

```markdown
## Progress Update
Status: <backlog | todo | in_progress | done | cancelled>

What changed:
- <High-signal change>

Evidence:
- <Command output summary, file refs, API response, screenshot, log, or memory ID>

Blockers / Risks:
- <Blocker or "None">

Next:
- <Next action>
```

## Final Handoff Comment Template

```markdown
## Final Handoff
Outcome: <completed / partially completed / blocked>

Completed:
- <Concrete completed item>

Validation:
- <Command/manual QA/API check and result>

Memory Module records:
- Context memory: <id>
- Tasks: <ids>
- Related epics/cycles/labels: <ids/names>

Residual risks:
- <Risk or "None">

Next session:
Use $memory-module-handoff. Read <record IDs>. Continue from <exact next step>.
```

## Quality Checklist

- The task can be started by a fresh agent without reading chat history.
- The body names the block/project and all relevant record IDs.
- The title is an outcome, not an activity.
- DoR and DoD are both present.
- Validation is specific and executable.
- Non-goals prevent scope creep.
- Open questions are explicit.
- Important context is in Memory Module records, not only in chat.
