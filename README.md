# Memory Module Handoff Skill

Codex skill for using Memory Module as the system of record for software project handoffs.

It helps agents prepare, enrich, register, and continue software work using Memory Module memories, task/work items, blocks, labels, cycles, epics/modules, comments, and saved views.

## Install

Install globally for Codex:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/samarameneses/memory-module-handoff-skill.git ~/.codex/skills/memory-module-handoff
```

Update an existing install:

```bash
cd ~/.codex/skills/memory-module-handoff
git pull
```

Reinstall cleanly:

```bash
rm -rf ~/.codex/skills/memory-module-handoff
git clone https://github.com/samarameneses/memory-module-handoff-skill.git ~/.codex/skills/memory-module-handoff
```

## Use

Invoke explicitly:

```text
Use $memory-module-handoff to register this project work in Memory Module and create self-sufficient tasks with full handoff context.
```

## Contents

```text
memory-module-handoff-skill/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── api-and-data-model.md
    └── task-frame.md
```

## Requirements

The skill works best when a Memory Module MCP server is available. It can also guide REST API usage when MCP access is missing.
