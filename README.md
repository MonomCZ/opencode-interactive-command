# opencode-interactive-command

A custom OpenCode command that configures how frequently the AI asks you questions during development.

## Prerequisites

- [OpenCode](https://opencode.dev) installed and on PATH

## Installation

### Automatic (recommended)

Copy the following prompt into your OpenCode session:

```text
Install the /interactive custom command from this repository.

Before installing, use your question tool to ask me where I want the command installed:

- Global — ~/.config/opencode/commands/ (available in all projects)
- Project — .opencode/commands/ (available only in the current project)

Wait for my selection before proceeding.

Then:
1. Create the selected directory if it doesn't exist.
2. Copy commands/interactive.md into that directory.
3. Do not modify the original command file.
4. Verify that the file was copied successfully.
5. Tell me where it was installed.

If the question tool is unavailable, ask me using your normal interaction instead. Do not silently choose an installation location.
```

The agent will ask you where to install the command and handle the installation automatically.

### Manual

**Global (all projects):**
```bash
mkdir -p ~/.config/opencode/commands/
cp commands/interactive.md ~/.config/opencode/commands/
```

**Project-only (current project):**
```bash
mkdir -p .opencode/commands/
cp commands/interactive.md .opencode/commands/
```

OpenCode loads the command automatically on your next session.

## Usage

Run in your OpenCode session:

```sh
/interactive
```

You will be prompted to select a questioning preference:

```
How frequently do you want the AI to ask questions?

  ○ Everything — Ask about nearly every decision, including minor implementation details
  ● Balanced — Ask about meaningful decisions, unclear requirements, and trade-offs (recommended)
  ○ Major decisions only — Ask only about significant architectural, compatibility, or design choices
  ○ Nothing — Disable interactive questioning entirely
```

## Available Preferences

- **Everything** — Ask about nearly every decision, including minor implementation details
- **Balanced** — Ask about meaningful decisions, unclear requirements, and trade-offs (recommended)
- **Major decisions only** — Ask only about significant architectural, compatibility, or design choices
- **Nothing** — Disable interactive questioning entirely

## Default Behavior

If you don't respond within the timeout, the command assumes you're away and chooses the most reasonable default based on project context. It prefers "Balanced" in most cases.

## AGENTS.md Integration

The command updates your project's `AGENTS.md` file with an "Interactive Questioning — HIGH PRIORITY" section that your OpenCode session follows during development.

## Status

Actively maintained — compatible with current OpenCode releases.

## License

[MIT](LICENSE) © MonomCZ