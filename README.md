# Agent Seed

This is an early pattern for a project-local AI knowledge base.

The idea is simple: drop a small `CLAUDE.md` into a repo, let it bootstrap a `.claude/kb/` folder when needed, and give agents a durable place to keep project context without mixing human-authored reference material with agent-maintained notes.

## Why

Agent-maintained project context can be very useful, but retraining every new session by hand gets old. This seed tries to make that behavior reusable:

- human-maintained guidance lives in `.claude/kb/author/`
- agent-maintained working context lives in `.claude/kb/agent/`
- the shared index keeps the KB easy to navigate
- the seed can later be cleaned up so the project feels initialized, not scaffolded

## How To Use

Copy `.claude/CLAUDE.md` into a project and let an agent read it before doing project work. If the KB does not exist yet, the seed tells the agent how to create it. After the KB is initialized, the seed can be compacted into normal project instructions.

This is still just an idea being shaped, not a finished framework.
