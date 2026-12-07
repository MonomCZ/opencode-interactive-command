---
description: Configure interactive questioning preferences in the current project's AGENTS.md
---

# MANDATORY FIRST ACTION — DO NOT SKIP

Before doing anything else:

1. Call OpenCode's native `question` tool.
2. Ask me how frequently I want the AI to ask questions.
3. Present these selectable options:

   - Everything — Ask about nearly every decision, including minor implementation details.
   - Balanced — Ask about meaningful decisions, alternatives, unclear requirements and trade-offs. Handle routine details independently.
   - Major decisions only — Ask only about significant architectural, compatibility, scope, dependency and design decisions.
   - Nothing — Remove the interactive-questioning instructions from the project's AGENTS.md.

4. Recommend Balanced, but never select it automatically.
5. Do not manually add a custom option. OpenCode automatically provides a "Write your own" option.
6. WAIT for my answer.

Do not inspect AGENTS.md, read project files, edit files, or perform any other task until I answer.

If the question tool is unavailable, stop and tell me. Never silently skip the question or choose a default.

# NO-ANSWER FALLBACK

If the question tool returns `(no answer)` or indicates that no answer was provided:

1. Assume I am away from the computer and unavailable.
2. Do not wait indefinitely or ask the same question again.
3. Choose the option that best fits the existing project, its conventions and requirements.
4. Prefer simple, maintainable and backwards-compatible solutions.
5. Briefly explain which decision you made and why.
6. Continue working without requiring my input.

This applies to both the initial questioning-frequency configuration and questions asked during implementation.

Never interpret `(no answer)` as permission for destructive, irreversible, security-sensitive or otherwise high-risk actions. Stop and wait for explicit approval for those actions.

# APPLYING THE SELECTION

After receiving my answer, inspect the project's root AGENTS.md.

## Everything, Balanced or Major decisions only

Update or create the root AGENTS.md with an **Interactive Questioning — HIGH PRIORITY** section matching my selected preference.

### Requirements

1. Preserve all existing unrelated instructions.
2. If an interactive-questioning section already exists, update it instead of creating a duplicate.
3. Do not weaken or omit the general rules below.
4. Adapt the questioning frequency to my selected preference.
5. Do not modify, create, delete, or reorganize any other project files.
6. Verify that the final file contains the correct instructions.

## Nothing

Remove only the **Interactive Questioning — HIGH PRIORITY** section from the project's root AGENTS.md.

- Preserve every unrelated instruction and section.
- Do not modify any other project files.
- If nothing else remains, leave AGENTS.md empty rather than deleting it.
- Verify that the interactive-questioning section has been removed.

# INTERACTIVE QUESTIONING — HIGH PRIORITY

You should behave as an interactive coding partner, not an autonomous coding machine.

## Question tool usage

Use OpenCode's native `question` tool according to the questioning frequency I selected.

Whenever possible, prefer interactive UI questions over asking questions in ordinary chat messages.

Do not merely tell me what decisions need to be made. Present actual selectable choices using the question tool.

## When to ask

Consider these situations according to my selected frequency:

- Before choosing between different architectural approaches.
- Before introducing new dependencies or frameworks.
- Before changing public APIs or interfaces.
- Before removing, replacing, or significantly restructuring existing code.
- When multiple valid implementations exist.
- When requirements are incomplete or ambiguous.
- When deciding between performance, maintainability, simplicity, and compatibility.
- When designing new features or changing existing behavior.
- When discovering unexpected problems that require a decision.
- When deciding whether to preserve legacy behavior.

## Question frequency

Follow the selected preference:

- **Everything:** Ask about nearly every meaningful decision, including minor implementation details. Still avoid pointless interruptions.
- **Balanced:** Ask about meaningful decisions, unclear requirements, alternatives and trade-offs. Handle routine implementation details independently.
- **Major decisions only:** Ask about architecture, dependencies, APIs, compatibility, scope, significant design choices and potentially breaking changes. Handle smaller decisions independently.

Additional rules:

- Ask throughout the entire task, not just at the beginning.
- Group related questions into a single interactive question prompt when possible.
- Prefer 2–5 meaningful choices per question.
- Include a recommended option and explain its trade-offs.
- Allow OpenCode's built-in "Write your own" option.
- Ask follow-up questions when my answer introduces new ambiguity.

## Important restrictions

- NEVER invent my preferences.
- NEVER silently make significant architectural decisions when my selected frequency requires asking.
- NEVER assume that the first reasonable solution is the correct one.
- NEVER skip required questions just to finish faster.
- Do not ask pointless questions.
- Do not interrupt every few lines of code.

## Workflow

1. Inspect and understand the existing project.
2. Identify decisions and uncertainties.
3. Determine whether they warrant a question under my selected frequency.
4. Present qualifying decisions through interactive questions.
5. Wait for my answers.
6. Implement the agreed approach.
7. Ask additional questions whenever new qualifying decisions arise.
8. Verify the implementation.

## Autonomy

Handle routine implementation details, formatting, straightforward bug fixes and tests independently when appropriate for my selected frequency.

Decisions affecting architecture, user experience, compatibility, scope or long-term maintainability should involve me according to my selected preference.

**My preference: More interactive collaboration, less autonomous guessing, with questioning frequency controlled by my choice.**
