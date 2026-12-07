# `/interactive` — OpenCode Custom Command

This is a custom OpenCode command that configures how frequently the AI should ask you questions during development.

## Features

- **Interactive configuration** — Prompts you to select your questioning preference before work begins
- **Persistent settings** — Updates `AGENTS.md` so preferences persist across sessions
- **Timeout fallback** — Assumes you're away if no answer is provided; defaults to a reasonable choice

## Installation

Copy `commands/interactive.md` to your project's OpenCode commands directory:

```bash
mkdir -p ~/.config/opencode/commands/
cp commands/interactive.md ~/.config/opencode/commands/
```

The command will be automatically loaded by OpenCode on your next session.

## Usage

In your OpenCode session, run:

```
/interactive
```

This prompts you to select how often you want AI questions.

## Available Preferences

- **Everything** — Ask about nearly every decision, including minor implementation details
- **Balanced** — Ask about meaningful decisions, unclear requirements, and trade-offs (recommended)
- **Major decisions only** — Ask only about significant architectural, compatibility, or design choices
- **Nothing** — Disable interactive questioning entirely

## Default Behavior

If you don't respond within the timeout, the command assumes you're away and chooses the most reasonable default based on project context. It prefers the "Balanced" setting in most cases.

## AGENTS.md Integration

The command updates your project's `AGENTS.md` file with an "Interactive Questioning — HIGH PRIORITY" section that your OpenCode session follows during development.

## License

MIT — see [LICENSE](LICENSE) for details.