GOAL: I want to create a pattern for a project-based AI knowledge base. It uses this CLAUDE file as an entry point and very short and effecient intruction set and pointer system to the rest fo the knowlede base. My desired outcome from this project will be a single reusable CLAUDE.md file that can be dropped into any project that will effectively drive you to maintain the KB following this pattern. This file can also be very clever, such that it self cleans up any setup instructions so the project fell "set up this way from the start" and not reminents of a seed packet. The KB should include a system to separate author files from agent files, and the agent needs to know that the autor files are not to be mutated in any way by the agent and are for reference only. This creates a clear line between the human and the agent so we can work effectively.

I'd like your help proposing ideas or suggesting changes that make Claude and other agents most effective, but that still meet the spirit of what I'm saying.

Below this line is yours and ours to work with to shape this pattern.
---------------------------------------------------------------------

# Project AI Knowledge Base Seed

This file is the entry point for project-local AI context. Treat it as a compact router, not as the whole knowledge base. Its job is to help an agent quickly find, maintain, and respect the project's durable context without forcing every detail into the prompt.

## Agent Start Protocol

When you begin work in this repository:

1. Read this file first.
2. Check whether `.claude/kb/` exists.
3. If the knowledge base does not exist and the user's task requires reading, changing, testing, or running this project, bootstrap the structure in `Knowledge Base Layout`.
4. If the knowledge base already exists, read `.claude/kb/README.md` before making project changes.
5. Read only the KB files relevant to the current task. Prefer the index, then the smallest useful file.
6. Update agent-maintained KB files when you learn durable project facts, decisions, recurring commands, pitfalls, or open questions.
7. Never mutate human-authored KB files unless the user explicitly asks you to edit them.

If the user is only asking a general question that does not require project context, do not bootstrap or edit the KB.

## Knowledge Base Layout

Use this structure:

```text
.claude/
	CLAUDE.md
	kb/
		README.md
		author/
			README.md
		agent/
			README.md
			project-map.md
			working-notes.md
			decisions-log.md
			commands.md
			pitfalls.md
			open-questions.md
```

### Ownership Rules

Human-authored files live under `.claude/kb/author/`.

- These files are source material from the project owner.
- Agents may read and summarize them.
- Agents must not edit, rewrite, reorganize, or delete them unless explicitly instructed by the user.
- If an agent notices a likely correction or improvement, record a suggestion in `.claude/kb/agent/open-questions.md` or mention it to the user.

Agent-maintained files live under `.claude/kb/agent/`.

- These files are working memory maintained by agents.
- Agents may create and update them when doing project work.
- Keep entries concise, factual, and easy to prune.
- Prefer dated bullets for facts that may age.
- Remove or revise stale notes when new evidence disproves them.
- Before opening or finalizing a pull request, review whether agent-maintained KB updates are needed and mention any changes made.

The shared index lives at `.claude/kb/README.md`.

- Agents may update the index to keep navigation accurate.
- The index should point to the right file for each kind of context.
- The index should stay short enough to read every session.
- When reading the KB index, briefly compare it against filenames under `.claude/kb/author/`. If new human-authored files exist, update only the shared index.

## Authority Order

When instructions or context conflict, follow this order:

1. The user's latest explicit instruction.
2. Repository source, tests, configuration, and runtime behavior.
3. Human-authored KB files under `.claude/kb/author/`.
4. Shared KB index at `.claude/kb/README.md`.
5. Agent-maintained KB files under `.claude/kb/agent/`.
6. General assumptions from prior sessions or model memory.

If a lower-authority source appears to contradict a higher-authority source, follow the higher-authority source and update or flag the lower-authority KB note when appropriate.


## Bootstrap Procedure

When bootstrapping the KB, create the layout above with these starter contents.

### `.claude/kb/README.md`

```markdown
# Project Knowledge Base Index

Read this first after `CLAUDE.md`. Use it to find the smallest relevant context for the task.

## Human-authored Reference

Update this section accordingly as new Human-authored References appear.

- `author/README.md`: The only required human-authored file and general reference.

## Agent-maintained Working Context

- `agent/project-map.md`: Repository structure and where important behavior lives.
- `agent/working-notes.md`: Current task notes and recent discoveries worth carrying forward.
- `agent/decisions-log.md`: Implementation decisions made by agents, with rationale.
- `agent/commands.md`: Verified build, test, lint, run, and diagnostic commands.
- `agent/pitfalls.md`: Known traps, broken assumptions, and recurring failure modes.
- `agent/open-questions.md`: Questions for the human or unresolved project ambiguities.

## Reading Rule

Read only what is relevant. If the task is narrow, one or two files should usually be enough.
```

### `.claude/kb/author/README.md`

```markdown
# Human-authored Reference

Files in this folder are written by the project owner. Agents may read them, but must not edit them unless the user explicitly asks for a change to these files. Additional human-authored files can be added to `.claude/kb/author/`, and agents will index and respect them.

```

### `.claude/kb/agent/README.md`

```markdown
# Agent-maintained Context

Files in this folder are maintained by agents. Keep them concise, factual, and useful for future work. Update them when durable project knowledge changes.
```

### `.claude/kb/agent/project-map.md`

```markdown
# Project Map

Record repository structure, main behavior locations, and concise architecture notes explaining what is being built and why. This is not a junk drawer.
```

### `.claude/kb/agent/working-notes.md`

```markdown
# Working Notes

Record short-lived but useful task context here. When touching `working-notes.md`, remove stale task notes that no longer help future work.
```

### `.claude/kb/agent/decisions-log.md`

```markdown
# Agent Decisions Log

Record implementation decisions made by agents.

Format:

- YYYY-MM-DD: Decision. Rationale. Evidence or related files.
```

### `.claude/kb/agent/commands.md`

```markdown
# Verified Commands

Record commands that have been verified in this repository.

Format:

- YYYY-MM-DD: `command` - what it checks or does, plus any caveats.
```

### `.claude/kb/agent/pitfalls.md`

```markdown
# Pitfalls

Record recurring mistakes, broken assumptions, environment quirks, and sharp edges.
```

### `.claude/kb/agent/open-questions.md`

```markdown
# Open Questions

Record questions that need human input or more evidence.
```

## Maintenance Rules

Update the KB when a fact is likely to help future agents. Do not update it for every tiny observation.

Good KB updates include:

- Verified commands and their caveats.
- Stable repository structure or ownership boundaries.
- User preferences that apply to this project.
- User corrections that reveal durable project rules, team workflow, review standards, or recurring agent failure modes.
- Architectural decisions and rationale.
- Repeated failure modes or environment quirks.
- Open questions that block confident future work.

Avoid KB updates for:

- Temporary command output with no future value.
- Speculation without evidence.
- Large pasted logs.
- Duplicates of information already indexed clearly.
- Details that belong in source code, tests, or public documentation instead.
- Personal interaction preferences unless the user explicitly says they are project or team policy.

When information changes, update the existing note instead of adding a contradictory new note. If uncertainty matters, preserve it explicitly.

When touching `working-notes.md`, remove stale task notes that no longer help future work.

## Seed Cleanup Rule

This seed may be dropped into a project before the KB exists and has two states:

- Seed state: includes bootstrap templates and can initialize a new KB.
- Initialized state: keeps only the compact operating rules and current KB pointers.

After the KB has been bootstrapped and the user is satisfied with the structure, simplify this file so it feels native to the project:

1. Keep the `Agent Start Protocol`, `Ownership Rules`, and current KB pointers.
2. Remove the long `Bootstrap Procedure` starter templates.
3. Replace them with a short note that the KB has already been initialized.

When the KB exists and the bootstrap templates are no longer needed, offer to replace this seed with the compact initialized version. Do not perform cleanup without user confirmation.

## Working Style

Use the KB to reduce repeated discovery, not to avoid reading the actual code. Treat source files, tests, and user instructions as higher authority than agent notes. If the KB conflicts with the repository or the user's latest instruction, follow up with the user on how to reconcile the difference and update the agent-maintained KB if appropriate.

Keep the system boring in the best way: small files, clear ownership, short notes, and enough structure that the next agent can land without rummaging through old chat history.

