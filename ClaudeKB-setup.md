# Project AI Knowledge Base Setup Runbook

Use this runbook only when the user explicitly asks you to set up a project-local AI knowledge base in the current repository.

This file is not the project instruction file. Its job is to set up OpenSpec, create the project instruction file, create the KB layout, and then get out of the way.

## Goal

Create a small project-local knowledge base that helps future agents quickly find durable project context while preserving a clear ownership boundary between human-authored reference material and agent-maintained working notes.

The setup should leave behind a normal project-local AI context, not a visible seed/scaffold story.

## Setup Rules

- Do not edit existing human-authored project docs unless the user explicitly asks.
- Do not overwrite an existing `.claude/CLAUDE.md` or `.claude/kb/` without asking first.
- If a target file already exists, preserve it and ask before replacing or reorganizing it.
- Keep generated files concise. Empty, well-labeled files are better than speculative content.
- Do not run project build, test, deploy, format, migration, or cleanup commands as part of this setup unless the user explicitly asks.
- Treat this runbook as temporary setup guidance. Do not copy this whole file into `.claude/CLAUDE.md`.

## OpenSpec Setup

Complete this section before creating any KB files.

Install OpenSpec with skills, not slash commands, and make [code-aligned](https://github.com/anotherhobby/openspec-code-aligned-schema) the default schema.

1. Check for existing setup. If `openspec/` already exists, do not re-run init. Do only the steps below that are missing, and ask before replacing a default schema other than `spec-driven`.
2. Run `openspec --version`. This runbook needs OpenSpec 2.4 or later. If the CLI is missing or older, ask the user before installing or upgrading it. The standalone installer does not need Node.js:

   ```sh
   curl -fsSL https://openspec.dev/cli/install.sh | sh
   ```

3. Initialize from the repository root. OpenSpec 2.x installs only skills, and `--scope project` keeps them in this repository. Replace `claude` with a comma-separated list if the user wants other tools too.

   ```sh
   openspec init --tools claude --scope project
   ```

4. Add the schema. The folder must be named `code-aligned`:

   ```sh
   git submodule add https://github.com/anotherhobby/openspec-code-aligned-schema.git openspec/schemas/code-aligned
   ```

5. In `openspec/config.yaml`, change the top-level `schema:` value to `code-aligned`. Leave the rest of the file as it is:

   ```yaml
   schema: code-aligned
   ```

   Do not edit the schema to fit this project. Put project-specific alignment checks under `rules:` in the same file, so the submodule can still take updates:

   ```yaml
   rules:
     alignment:
       - <a check specific to this project>
   ```

   Add a rule only when the user gives you one. Do not add the placeholder.

6. Verify the result:

   ```sh
   openspec schema which code-aligned
   openspec schema validate code-aligned
   ```

   Confirm that the `openspec-*` skills are in `.agents/skills/`, that `.claude/skills/` links to them, and that there are no OpenSpec commands under `.claude/commands/`. Both skills folders and `openspec/` belong in version control.

If a step fails, stop and tell the user before continuing to the KB setup.

## Files To Create

Create this structure if it does not already exist:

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

## `.claude/CLAUDE.md`

Create `.claude/CLAUDE.md` with this content:

```markdown
# Project AI Knowledge Base

This repository has a project-local AI knowledge base under `.claude/kb/`. Use it to find and maintain durable project context without overloading this file.

## Agent Start Protocol

When you begin project work in this repository:

1. Read this file first.
2. Read `.claude/kb/README.md` before making project changes.
3. Read only the KB files relevant to the current task. Prefer the index, then the smallest useful file.
4. Update agent-maintained KB files when you learn durable project facts, recurring commands, or decisions not captured in OpenSpec. Pitfalls and open questions need maintainer approval first; see Maintenance Rules.
5. Never mutate human-authored KB files unless the user explicitly asks you to edit them.

If the user is only asking a general question that does not require project context, do not read or edit the KB.

## Ownership Rules

Human-authored files live under `.claude/kb/author/`.

- These files are source material from project maintainers.
- Agents may read and summarize them.
- Agents must not edit, rewrite, reorganize, or delete them unless explicitly instructed by the user.
- If an agent notices a likely correction or improvement, mention it to the user and ask whether to record it in `.claude/kb/agent/open-questions.md`.

Agent-maintained files live under `.claude/kb/agent/`.

- These files are working memory maintained by agents.
- Agents may create and update them when doing project work, except that new entries in `pitfalls.md` and `open-questions.md` need maintainer approval first.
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

## Maintenance Rules

Update the KB when a fact is likely to help future agents. Do not update it for every tiny observation.

Good KB updates include:

- Verified commands and their caveats.
- Stable repository structure or ownership boundaries.
- User preferences that apply to this project.
- User corrections that reveal durable project rules, team workflow, review standards, or recurring agent failure modes.
- Architectural decisions and rationale not captured in OpenSpec.
- Repeated failure modes or environment quirks, once the maintainer approves the entry.
- Open questions that block confident future work, once the maintainer approves the entry.

Avoid KB updates for:

- Temporary command output with no future value.
- Speculation without evidence.
- Large pasted logs.
- Duplicates of information already indexed clearly.
- Decisions captured anywhere under `openspec/`, including active changes, specs, and archived changes.
- Details that belong in source code, tests, or public documentation instead.
- Personal interaction preferences unless the user explicitly says they are project or team policy.

Before adding an item to `pitfalls.md` or `open-questions.md`, describe the issue to the maintainer and ask whether it can be added. Add it only after they agree. If they answer the question or resolve the issue instead, do not add it.

Before adding an item to `decisions-log.md`, check whether the decision is captured under `openspec/`. If it is, do not log it. The decisions log is only for decisions that OpenSpec does not capture.

When preserving a correction, translate it into an action-oriented project rule with rationale or evidence. Prefer "Do not use X for Y because Z" over "The user dislikes X."

If an agent-maintained note appears to describe team policy, ask the maintainer whether to record it as a proposal in `.claude/kb/agent/open-questions.md`. Do not move it into `.claude/kb/author/` unless a human maintainer explicitly writes or approves it.

When information changes, update the existing note instead of adding a contradictory new note. If uncertainty matters, preserve it explicitly.

When touching `working-notes.md`, remove stale task notes that no longer help future work.

## Working Style

Use the KB to reduce repeated discovery, not to avoid reading the actual code. Treat source files, tests, and user instructions as higher authority than agent notes. If the KB conflicts with the repository or the user's latest instruction, follow up with the user on how to reconcile the difference and update the agent-maintained KB if appropriate.

Keep the system boring in the best way: small files, clear ownership, short notes, and enough structure that the next agent can land without rummaging through old chat history.
```

## `.claude/kb/README.md`

Create `.claude/kb/README.md` with this content:

```markdown
# Project Knowledge Base Index

Read this first after `.claude/CLAUDE.md`. Use it to find the smallest relevant context for the task.

## Human-authored Reference

Update this section as new human-authored reference files appear.

- `author/README.md`: The only required human-authored file and general reference.

## Agent-maintained Working Context

- `agent/project-map.md`: Repository structure, main behavior locations, and concise architecture notes.
- `agent/working-notes.md`: Current task notes and recent discoveries worth carrying forward.
- `agent/decisions-log.md`: Implementation decisions not captured in OpenSpec, with rationale.
- `agent/commands.md`: Verified build, test, lint, run, deploy, and diagnostic commands.
- `agent/pitfalls.md`: Maintainer-approved list of known traps, broken assumptions, and recurring failure modes.
- `agent/open-questions.md`: Maintainer-approved list of questions for humans and unresolved project ambiguities.

## Reading Rule

Read only what is relevant. If the task is narrow, one or two files should usually be enough.
```

## `.claude/kb/author/README.md`

Create `.claude/kb/author/README.md` with this content:

```markdown
# Human-authored Reference

Files in this folder are written by project maintainers. Agents may read them, but must not edit them unless the user explicitly asks for a change to these files.

Additional human-authored files can be added to `.claude/kb/author/`, and agents will index and respect them.
```

## `.claude/kb/agent/README.md`

Create `.claude/kb/agent/README.md` with this content:

```markdown
# Agent-maintained Context

Files in this folder are maintained by agents. Keep them concise, factual, and useful for future work. Update them when durable project knowledge changes. Ask the maintainer before adding to `pitfalls.md` or `open-questions.md`.
```

## `.claude/kb/agent/project-map.md`

Create `.claude/kb/agent/project-map.md` with this content:

```markdown
# Project Map

Record repository structure, main behavior locations, and concise architecture notes explaining what is being built and why. This is not a junk drawer.
```

## `.claude/kb/agent/working-notes.md`

Create `.claude/kb/agent/working-notes.md` with this content:

```markdown
# Working Notes

Record short-lived but useful task context here. When touching `working-notes.md`, remove stale task notes that no longer help future work.
```

## `.claude/kb/agent/decisions-log.md`

Create `.claude/kb/agent/decisions-log.md` with this content:

```markdown
# Agent Decisions Log

Record implementation decisions made by agents that are not captured in OpenSpec. Before adding one, check `openspec/`; if the decision is there, do not repeat it here.

Format:

- YYYY-MM-DD: Decision. Rationale. Evidence or related files.
```

## `.claude/kb/agent/commands.md`

Create `.claude/kb/agent/commands.md` with this content:

```markdown
# Verified Commands

Record commands that have been verified in this repository.

Format:

- YYYY-MM-DD: `command` - what it checks or does, plus any caveats.
```

## `.claude/kb/agent/pitfalls.md`

Create `.claude/kb/agent/pitfalls.md` with this content:

```markdown
# Pitfalls

Record recurring mistakes, broken assumptions, environment quirks, and sharp edges.

Describe the issue to the maintainer and get their approval before adding it here.
```

## `.claude/kb/agent/open-questions.md`

Create `.claude/kb/agent/open-questions.md` with this content:

```markdown
# Open Questions

Record questions that need human input or more evidence.

Ask the maintainer the question first, and add it here only if they agree it should be recorded.
```

## Final Check

After creating the files:

1. Confirm OpenSpec is installed with skills and `openspec/config.yaml` sets `schema: code-aligned`.
2. Confirm the KB layout exists.
3. Confirm `.claude/CLAUDE.md` points future agents to `.claude/kb/README.md`.
4. Confirm no human-authored files were overwritten.
5. Summarize what was created and mention any files skipped because they already existed.

If this appears to be an existing or mature repository, explain that the KB has been initialized but is not yet populated with project-specific context. Ask whether the user wants to run the existing-project intake runbook next.

Suggested wording:

```markdown
The project-local KB is initialized. This looks like an existing project, so the next useful step would be an intake pass that surveys the current repo and fills the agent-maintained KB with verified project context. Would you like me to run the existing-project KB intake next?
```
