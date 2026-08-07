# Existing Project KB Intake Prompt

Use this prompt only after the project AI knowledge base seed has initialized `.claude/kb/` and the user has explicitly agreed to build an initial KB from an existing repository.

Do not treat this prompt as normal startup behavior. It is a deliberate intake pass for mature or already-active projects.

## Goal

Build a first-pass, evidence-grounded project knowledge base that helps future agents work safely and quickly in this repo.

This is not a documentation rewrite and not a whole-codebase summary. Create a compact working map: important commands, project shape, ownership boundaries, operational risks, recurring patterns, and open questions.

## Ground Rules

- Do not edit human-authored KB files under `.claude/kb/author/`.
- Do not rewrite existing project docs into the KB.
- Do not treat inferred facts as confirmed facts.
- Do not run destructive commands, deployments, migrations, generators, cleanup commands, or formatters without explicit user approval.
- Record commands as verified only when you actually ran them successfully or observed their documented behavior from a trusted project source.
- Prefer short notes with evidence over broad summaries.
- Prefer pointers to existing docs over copying their content into the KB.
- Use recognizable repo conventions as navigation clues, not authority. The current repository files, docs, workflows, and runtime behavior are the facts.

## Preflight

1. Read `CLAUDE.md` or `.claude/CLAUDE.md`, whichever is the project's active seed entry point.
2. Read `.claude/kb/README.md`.
3. Confirm the KB layout exists.
4. Confirm the user has asked for this intake pass. If not, stop and ask before continuing.

## Intake Workflow

1. Survey existing source-of-truth files:
   - `README*`
   - docs folders
   - package, build, and dependency files
   - Makefiles, task runners, and scripts
   - CI/CD workflows
   - deployment, infrastructure, and release config
   - test config
   - devcontainer, editor, pre-commit, and static-analysis config
   - obvious app, service, worker, CLI, or library entry points
2. Identify the main project surfaces:
   - what is built
   - where the important code lives
   - how it is run locally
   - how it is tested
   - how it is deployed or released
   - generated files or folders agents should avoid
   - risky commands or workflows
   - existing docs future agents should read for specific tasks
3. Populate only the relevant agent-maintained KB files:
   - `.claude/kb/agent/project-map.md`
   - `.claude/kb/agent/commands.md`
   - `.claude/kb/agent/decisions-log.md`
   - `.claude/kb/agent/pitfalls.md`
   - `.claude/kb/agent/open-questions.md`
   - `.claude/kb/agent/working-notes.md` only for temporary intake notes
4. Put uncertain inferences in `open-questions.md`, not as facts in other KB files.
5. Keep the shared KB index accurate.
6. Finish with a concise summary of what was added, what was verified, and what needs human review.

## Evidence Standard

Write notes as durable project guidance, not guesses.

Prefer:

```markdown
- Use `make deploy` for normal device deployment. Evidence: Makefile target comment and README usage section.
```

Avoid:

```markdown
- This project probably uses Make for everything.
```

If a fact is based on inference, say so and place it in `open-questions.md` when it matters:

```markdown
- Inference: API code appears to live under `src/api/`; verify whether background workers also expose endpoints. Evidence: route files and service naming.
```

## CloudOps Project Conventions

For SPS CloudOps repos, use these conventions to navigate faster. Treat them as starting points to verify in the current repo, not facts to copy blindly.

- GitHub Actions is the usual CI/CD surface. Inspect `.github/workflows/` early, especially for build, test, deploy, release, branch, environment, AWS role, and account clues.
- Deployment and infrastructure files usually live under `deployment/`. Look there for CloudFormation/SAM templates, Lambda definitions, Step Functions state machines, IAM roles, parameters, tags, and environment-specific deployment shape.
- Application code normally lives under `src/`. Start there for runtime entry points, handlers, service modules, library code, and import paths.
- Tests normally live under `tests/`. Use test layout, fixtures, and coverage config to understand supported behavior and common validation commands.
- `Makefile` is often the command router. Read targets before running them; record safe commands separately from commands that deploy, mutate cloud resources, rewrite files, or configure GitHub.
- Python projects commonly use `pyproject.toml`, `uv.lock`, `uv run`, `ruff`, `pytest`, coverage XML, and sometimes Sonar config. Verify the exact versions and commands in the repo.
- AWS is the primary cloud signal when CloudOps deployment files are present. Look for account IDs, GitHub environments, OIDC role assumption, regions, CloudFormation stacks, S3 artifact buckets, ECR repositories, Lambda configuration, Step Functions, SSM parameters, Sentry, SumoLogic, and structured logging.
- Multi-account or multi-org deployment details are usually encoded in GitHub Actions, repository/environment variables, CloudFormation parameters, Make targets, or deployment docs. Capture only what the repo proves.
- Branch and environment conventions often matter. Check whether `dev`, `main`, release branches, or GitHub environments map to different AWS accounts or deployment stages.
- Project type can often be identified from `deployment/`, `.github/workflows/`, and `src/`: general Python library/tool, zip Lambda, container Lambda, Step Function workflow, scheduled job, or another AWS-backed service. Record the project type as verified only when the current files support it.

For CloudOps-style repos, write KB notes that help the next agent land quickly:

- In `project-map.md`, capture project type, main runtime entry points, important `src/` areas, deployment files, AWS service shape, GitHub Actions workflows, branch/environment clues, and existing docs to read for common tasks.
- In `commands.md`, capture verified `make`, `uv`, lint, test, and local-run commands with caveats. Note whether each command is read-only, local-only, or potentially mutating.
- In `pitfalls.md`, record deploy hazards, account/environment ambiguity, commands that mutate AWS or GitHub, generated files, packaging traps, stale docs, and anything that should not be run casually.
- In `open-questions.md`, record uncertain account mappings, unclear deployment ownership, project type ambiguity, unknown runtime entry points, and any convention that looks likely but is not proven.

During intake, do not run deploy or setup commands without explicit approval. This includes `aws cloudformation deploy`, `sam deploy`, CDK/Terraform/Pulumi apply commands, release artifact uploads, GitHub repo-configuration scripts, and any `make` target you have not read and classified.

## What To Write

Use `project-map.md` for repository shape, major components, entry points, generated areas, and existing docs worth reading before common tasks.

Use `commands.md` for commands that are verified or clearly documented. Include what each command checks or does and any caveats.

Use `decisions-log.md` only for decisions supported by evidence such as ADRs, docs, comments, commit history, or repeated project structure. Do not invent rationale.

Use `pitfalls.md` for dangerous commands, surprising behavior, environment traps, stale docs, generated files, flaky checks, release hazards, or repeated failure modes.

Use `open-questions.md` for assumptions, uncertain ownership, unclear workflows, contradictory docs, and possible team policies that need maintainer approval.

Use `working-notes.md` only for temporary intake notes. Prune it before finishing if the notes no longer help future agents.

## Post-Bootstrap Handoff Guidance

This section is for the seed/bootstrap flow that decides whether to offer this prompt, not for an intake already approved by the user.

After laying down the KB structure, adding any optional intake prompt file, and completing seed cleanup, check whether the repository appears mature or recently scaffolded.

Signals of an existing mature repo may include:

- substantial source history or multiple app/service areas
- CI/CD workflows
- deployment or release configuration
- tests, migrations, scripts, or operational docs
- CloudOps project signals such as uv, Make, GitHub Actions, CloudFormation, AWS account environments, or Lambda/Step Functions deployment files
- existing architecture docs or decision records
- production-like environment examples
- accumulated conventions, generated artifacts, or compatibility constraints

Signals of a recently scaffolded repo may include:

- mostly default framework files
- little project-specific source
- no meaningful docs beyond generated README content
- no established test, deploy, or release workflow

If the repo appears mature, do not begin intake automatically. Explain briefly:

```markdown
This looks like an existing project rather than a fresh scaffold. I can build an initial project KB from the current repo state by surveying docs, build/test/deploy config, entry points, and operational risks. This is a larger upfront pass, and I will keep inferred facts separate from verified facts. Would you like me to begin that KB intake now?
```

If the repo appears recently scaffolded, say so and continue with normal incremental KB maintenance instead of a large intake.