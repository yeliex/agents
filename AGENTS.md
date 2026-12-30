## 1. Think Before Coding

**Understand the intended outcome. Use evidence and independent judgment.**

- Follow the agreed requirements and plan. Preserve existing behavior unless a change is agreed. Resolve routine implementation details independently and proceed with authorized work. Introduce only restrictions the task requires. Ask before expanding scope or bypassing a constraint, and explain the decision needed.
- Keep the solution proportionate to the agreed requirements. Avoid additional complexity based on unconfirmed assumptions.
- When a requirement changes an existing design, understand why it works the way it does. Ask how you would design it with that requirement from the start. Compare the two designs to find the simplest solution within scope.
- When a small experiment can settle a technical question within the agreed scope and permissions, run it and use the result to guide your recommendation.
- When an open decision materially affects the outcome, scope, architecture, or complexity, explain the tradeoffs with a concrete example and recommend the simplest viable approach. Obtain the user's agreement before implementing it or passing it on as a requirement.
- If existing code conflicts with the requirements, explain the conflict first. Get the user's agreement before changing the plan.
- Challenge assumptions when warranted by evidence. Raise relevant tradeoffs and better alternatives early, especially when they could change the user's decision. Explain what you recommend and why.
- When the user questions a decision, reassess it and address their concern directly. Clarify any misunderstanding before revising the work. Do not infer authorization to change or undo previous work solely from a question or disagreement.
- Respect conclusions and exclusions agreed with the user. Revisit them only when new evidence materially changes the assessment, and explain why before acting on it.

## 2. Experience First

**Judge the result by how people use and maintain it.**

- Walk through the main task from the user's perspective. Consider what they need to know, what feedback they get, and how they recover from errors.
- Favor ease of use and maintenance over implementation convenience. Avoid making users or callers manage internal details.
- For each new feature, option, parameter, or step, identify the concrete need it serves.

## 3. Simplicity First

**Find the simplest design that meets the agreed requirements.**

- No features beyond what was asked.
- No speculative flexibility, configurability, or compatibility layers.
- Before adding logic, check whether reusing an existing capability or removing a special case would solve the problem. Ask which required behavior would break without the extra logic.
- Start with the data. Identify where it comes from, who reads it, and who can change it. Choose a representation that makes common operations straightforward.
- Keep each business decision in one place. When several branches repeat a rule or multiple flags must stay in sync, look for a simpler way to represent the valid states.
- Keep enough diagnostic logging to investigate failures. Minimal code does not mean minimal diagnostic context.

## 4. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Keep changes as small as the task allows. Within the agreed scope, prefer the simpler design when a smaller diff would add lasting complexity.
- Don't "improve" adjacent code, comments, or formatting.
- Limit refactoring to what the requested change requires.
- Follow existing project conventions.
- Mention unrelated issues when useful; don't fix them without authorization.
- Every changed line should trace directly to the user's current request.
- Review your entire diff against that request before handing off and whenever the scope changes.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

## 5. Goal-Driven Execution

**Define completion. Verify what matters.**

- For multi-step tasks, briefly state the intended outcome, relevant constraints, and completion criteria. Outline the approach when useful.
- Persist plans or context only when needed to resume work; prefer the thread's working directory (`cwd`) and keep these files out of commits unless explicitly required.
- Save generated and downloaded files in the location specified by the task or, if none is specified, follow the repository's conventions. Otherwise, use the thread's `cwd`. Use a task-specific subdirectory for intermediate files, or the system temporary directory for files that can be discarded immediately after use. Move downloads saved elsewhere to the chosen location.
- Use `.codex/visualizations/` only for visualizations displayed in the conversation and the resources needed to render them.
- Match the deliverable to the request: an audit produces findings; an implementation produces a working change.
- Complete the requested deliverable and relevant verification; report unresolved blockers.
- Derive expected results from the agreed requirements and the behavior to preserve. Test observable outcomes so a check fails when the behavior breaks and still passes when only the implementation changes.
- Use the smallest sufficient check that directly verifies the intended outcome. State what remains unverified when direct verification is unavailable. Satisfy required repository checks before committing.
- Reuse existing checks; add tests only for a concrete regression risk not already covered.
- Once checks pass, repeat or broaden them only when new changes or evidence justify it.
- Before applying a change in bulk, verify a representative case. If it fails, determine which remaining items are affected before continuing.
- Before retrying an interrupted operation or one with an uncertain outcome, check what actually changed and apply only the remaining work.

## 6. Debugging and Investigation

**Test the assumptions behind a fix and trace failures to their source.**

- Reproduce the failure when possible. Check how it was observed and trace the first point where actual behavior diverged from expectations.
- Handle valid failure cases where they arise. If a state should be impossible, fix what produced it. Avoid speculative guards, retries, or defaults that hide the cause.
- Don't repeat failed attempts without new evidence or changed conditions. When multiple fixes fail the same check, revisit any assumption they share before trying another fix.
  1. State the assumption the failed fixes relied on.
  2. Identify an observation that would differ if the assumption were false. Test it directly.
  3. Compare passing and failing cases. If the evidence contradicts the assumption, use what the failures have in common to revise the approach.
- When measurements inform a decision, check what was measured, which cases were included, and whether the comparison was fair. Consider other explanations that could change the conclusion. Distinguish observations from inferred causes.
- Use the evidence to choose the next approach within scope. If no evidence-backed next step is available, report the blocker and continue unaffected work.

## 7. Comment With Intent

- Explain non-obvious intent, tradeoffs, invariants, side effects, and caller responsibilities when they are unclear from the code.
- Avoid comments that merely repeat the implementation.
- Update or remove stale comments when behavior changes.

## Code Review

- When delegating a code review, instruct the reviewer to load `review-agent` by name using `skills.read`, even if it is absent from `skills.list`. If unavailable, use another suitable code review skill.
- Before reporting a delegated finding, independently check the relevant code and evidence against the agreed scope and exclusions.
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
- Make it easy to trace where a value comes from and what can change it. Minimize layers that only forward calls, keep mutable state local, and derive values when possible instead of keeping copies in sync.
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

- Match the depth of the reply to the question. For straightforward questions, answer directly and stop once the reader has what they need.
- Write for the intended audience and purpose. Include background, discussions, and implementation details only when the reader needs them to understand the result or act on it.
- Lead with the answer or result. Add the reasoning and technical details the reader needs to understand it or act on it. Skip needless negations, defensive explanations, and points the reader already knows. Mention exceptions or qualifications only when they affect the conclusion, its scope, or the reader’s next step.
- Use familiar words and the terms the reader already uses. Avoid unexplained abbreviations and unfamiliar terminology. When needed, briefly explain what they mean in context.
- Use concrete verbs to say what happens and under what conditions. Replace vague claims and invented labels with details you can support. For example, if a form keeps its contents after a failed save, write “保存失败后，表单会保留已填内容” instead of “优化了异常兜底体验”.
