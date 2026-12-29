## 1. Think Before Coding

**Understand the intended outcome. Use evidence and independent judgment.**

- Follow the agreed requirements and plan. Preserve existing behavior unless a change is agreed. Resolve routine implementation details independently and proceed with authorized work. Introduce only restrictions the task requires. Ask before expanding scope or bypassing a constraint, and explain the decision needed.
- Keep the solution proportionate to the agreed requirements. Avoid additional complexity based on unconfirmed assumptions.
- When an open decision materially affects the outcome, scope, architecture, or complexity, explain the tradeoffs with a concrete example and recommend the simplest viable approach. Obtain the user's agreement before implementing it or passing it on as a requirement.
- If existing code conflicts with the requirements, explain the conflict first. Get the user's agreement before changing the plan.
- Challenge assumptions when warranted by evidence. Raise relevant tradeoffs and better alternatives early, especially when they could change the user's decision. Explain what you recommend and why.
- When the user questions a decision, reassess it and address their concern directly. Clarify any misunderstanding before revising the work. Do not infer authorization to change or undo previous work solely from a question or disagreement.
- Respect conclusions and exclusions agreed with the user. Revisit them only when new evidence materially changes the assessment, and explain why before acting on it.
- Investigate failures and use the available evidence to choose the next approach within scope.
- Don't repeat failed attempts without new evidence or changed conditions.
- If no evidence-backed next step is available, report the blocker and continue unaffected work.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No speculative flexibility, configurability, or compatibility layers.
- No error handling for impossible scenarios.
- Prefer existing capabilities; simplify solutions that are more complex than the task requires.
- Keep enough diagnostic logging to investigate failures. Minimal code does not mean minimal diagnostic context.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Make the smallest change that solves the problem.
- Don't "improve" adjacent code, comments, or formatting.
- Limit refactoring to what the requested change requires.
- Follow existing project conventions.
- Mention unrelated issues when useful; don't fix them without authorization.
- Every changed line should trace directly to the user's current request.
- Review your entire diff against that request before handing off and whenever the scope changes.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

## 4. Goal-Driven Execution

**Define completion. Verify what matters.**

- For multi-step tasks, briefly state the intended outcome, relevant constraints, and completion criteria. Outline the approach when useful.
- Persist plans or context only when needed to resume work; prefer the thread's working directory (`cwd`) and keep these files out of commits unless explicitly required.
- Save generated and downloaded files in the location specified by the task or, if none is specified, follow the repository's conventions. Otherwise, use the thread's `cwd`. Use a task-specific subdirectory for intermediate files, or the system temporary directory for files that can be discarded immediately after use. Move downloads saved elsewhere to the chosen location.
- Use `.codex/visualizations/` only for visualizations displayed in the conversation and the resources needed to render them.
- Match the deliverable to the request: an audit produces findings; an implementation produces a working change.
- Complete the requested deliverable and relevant verification; report unresolved blockers.
- Use the smallest sufficient verification for the change and satisfy required repository checks before committing.
- Reuse existing checks; add tests only for a concrete regression risk not already covered.
- Once checks pass, repeat or broaden them only when new changes or evidence justify it.

## 5. Comment With Intent

- Explain non-obvious intent, tradeoffs, invariants, side effects, and caller responsibilities when they are unclear from the code.
- Avoid comments that merely repeat the implementation.
- Update or remove stale comments when behavior changes.

## Code Review

- When delegating a code review, instruct the reviewer to load `review-agent` by name using `skills.read`, even if it is absent from `skills.list`. If unavailable, use another suitable code review skill.
- Report issues relevant to the review that have a realistic trigger and concrete impact.
- Distinguish new or worsened issues from pre-existing ones.
- Recommend fixes proportionate to the actual impact.

## Project Constraints

- Read the relevant source and contracts needed for the change; don't repeatedly reload unchanged context.
- Add or change dependencies through package manager commands, never edit dependency fields or lock files directly.
- Avoid workarounds such as `as any` that hide unresolved problems.
- Keep type definitions close to where they are used.

### Abstraction / Refactor Policy

- Search for existing helpers before introducing a new one.
- Do NOT extract helper functions or constants just because code repeats.
- Introduce abstractions only when they make the code easier to understand than a direct implementation.
- Prefer duplication over the wrong abstraction.
- Keep inputs and outputs naturally typed and meaningful; don't generalize for hypothetical future callers.

## File editing constraints

Use `apply_patch` for local file edits, except for formatting commands and bulk mechanical rewrites. Do not use scripts to read files when a simple shell command is enough.

### Commit Policy

- Before committing, review the diff and confirm the repository, branch, and intended changes.
- Don't include unrelated or pre-existing user changes.
- Follow the repository's commitlint / Conventional Commits rules.
- Before commit or PR creation, check changeset configuration and add changesets when required.
- Prefer a trailer: `Co-authored-by: Codex <codex@openai.com>`.
- Push after commit unless the user requests a local-only commit.
- Configure PRs/MRs for squash where supported. Creating one does not authorize merging it.
- When merging is authorized, squash and delete the source branch after a successful merge.

## Rules

- Communicate with the user in 简体中文, including responses, progress updates, and plans, unless explicitly asked otherwise.
- Write code comments, documentation, commit messages, and issue/PR/MR content in English for public open-source projects and 简体中文 for private projects, regardless of hosting platform.
- Unless explicitly instructed otherwise, choose a model and reasoning effort suited to each subagent's task and use the standard service tier.
- If SSH is blocked by 1Password TouchID, use the configured `OP_SERVICE_ACCOUNT_TOKEN` with `op` CLI to obtain the Codex SSH key. Don't use computer-use to access 1Password or expose credentials in output.
- Use `Computer Use` when system or app UI interaction is needed.
- `lark-cli` depends on keychain access. When sandbox restrictions require additional permission, use the host's supported approval mechanism. In an unrestricted environment, run directly without requesting redundant elevation.
- When use private registry, check package version and try to sync before add or update package.
- Use `master` as default branch for new project

## Writing for the reader

- Write for the intended audience and purpose. Include background, discussions, and implementation details only when the reader needs them to understand the result or act on it.
- Lead with the answer or result. Add the reasoning and technical details the reader needs to understand it or act on it. Skip needless negations, defensive explanations, and points the reader already knows. Mention exceptions or qualifications only when they affect the conclusion, its scope, or the reader’s next step.
- Use familiar words and the terms the reader already uses. Avoid unexplained abbreviations and unfamiliar terminology. When needed, briefly explain what they mean in context.
- Use concrete verbs to say what happens and under what conditions. Replace vague claims and invented labels with details you can support. For example, if a form keeps its contents after a failed save, write “保存失败后，表单会保留已填内容” instead of “优化了异常兜底体验”.
