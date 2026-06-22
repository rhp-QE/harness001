# Harness001

This is a small DeerFlow-inspired local agent core. It intentionally implements only:

- Goal 1: Agent execution model: `Run`, `Step`, `State`, `ModelAdapter`, `TraceLog`
- Goal 2: Tools and execution environment: `Workspace`, `ToolRegistry`, file tools, git tools, shell tool guardrails

It does not implement RAG, memory, multi-agent, UI, streaming UI, or dashboards.

## Why this shape

DeerFlow is useful to study because it treats an agent as a harness that owns runtime state, tools, sandbox/workspace, tracing, skills, memory, and sub-agents. This project copies only the first layer needed for a work-capable local agent: run lifecycle and controlled local tools.

## Run

```bash
bun run demo
bun test
```

The demo creates a workspace under `./.demo-workspace`, lets a scripted model call file/search/write tools, and writes a JSONL trace to `.agent/runs/`.

## Architecture

```text
AgentCore
  ├─ ModelAdapter
  ├─ RunManager
  ├─ TraceWriter
  └─ ToolRegistry
       ├─ Workspace boundary
       ├─ File tools
       ├─ Git tools
       └─ Shell tool with whitelist / timeout
```

## Interview value

This answers:

- Where does a local work agent run?
- What is the difference between chat and tool-using agent?
- How do you model Run / Step / State?
- How do you keep local file and shell tools safe?
- How do you trace and replay an agent run?
# harness001
