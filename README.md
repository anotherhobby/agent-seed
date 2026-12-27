# Agent Seed

This is an early pattern for a project-local AI knowledge base.

## Why

Agent-maintained project context can be very useful, but retraining every new session by hand gets old. This seed tries to make that behavior reusable:

- human-maintained guidance lives in `.claude/kb/author/`
- agent-maintained working context lives in `.claude/kb/agent/`
- the shared index keeps the KB easy to navigate
- the agent is instructed to maintain the KB over the life of the project.

## How To Use

Tell your agent to run the [KB setup runbook](ClaudeKB-setup.md) in your target repo. It first sets up [OpenSpec](https://github.com/Fission-AI/OpenSpec) with skills and the [code-aligned](https://github.com/anotherhobby/openspec-code-aligned-schema) schema, then generates the `.claude/` knowledge base. From then forward, it'll manage memory in the way that the generated `.claude/CLAUDE.md` defines.