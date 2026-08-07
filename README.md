# Agent Seed

This is an early pattern for a project-local AI knowledge base.

## Why

Agent-maintained project context can be very useful, but retraining every new session by hand gets old. This seed tries to make that behavior reusable:

- human-maintained guidance lives in `.claude/kb/author/`
- agent-maintained working context lives in `.claude/kb/agent/`
- the shared index keeps the KB easy to navigate
- the seed can later be cleaned up so the project feels initialized, not scaffolded

## How To Use

Tell your agent to run the KB setup runbook in this repo, and it will generate the [.claude](.claude) directory that's in this repo. From then forward, it'll manage memory in the way that [CLAUDE.md](.claude/CLAUDE.md) defines.