# opencode-interactive-command

A custom OpenCode command that configures how frequently the AI asks you questions during development.

## Prerequisites

- [OpenCode](https://opencode.dev) installed and on PATH

## Installation

### Automatic (recommended)

Copy this prompt into your OpenCode session:

```text
Install the /interactive custom command from this GitHub repository:

https://github.com/MonomCZ/opencode-interactive-command

Follow these steps:

1. Ask me where I want to install the command:
   - Global — available in all projects
   - Project — available only in the current project

2. Wait for my answer before continuing.

3. Clone the repository:
   git clone https://github.com/MonomCZ/opencode-interactive-command.git

4. Install the command:
   - Global: copy commands/interactive.md to ~/.config/opencode/commands/interactive.md
   - Project: copy commands/interactive.md to .opencode/commands/interactive.md

5. Create the destination directory if it does not exist.

6. Verify that the command file was copied successfully.

7. Remove the temporary cloned repository after installation.

8. Tell me whether the installation succeeded and show me the installation path.

Important:
- Do not overwrite an existing interactive.md without asking me first.
- Do not silently choose the installation location.
- If you cannot use a question tool, ask me normally.
- Do not modify the command's contents.
```

OpenCode will clone the repository, ask where you want the command installed, and handle the installation automatically.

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