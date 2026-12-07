# OpenCode Custom Commands

This folder contains custom OpenCode command definitions that extend the default opencode CLI.

## What is OpenCode?

OpenCode is a development agent harness that allows you to work with AI models in a structured, reproducible way. You can define custom commands that it will load and execute when typed in the CLI.

The full OpenCode documentation and installation guide: https://opencode.dev

## Installing OpenCode

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation Steps

1. **Install via npm:**
```bash
npm install -g @opencode/core
```

2. **Or install via Homebrew (macOS/Linux):**
```bash
brew install opencode
```

3. **Or install via curl (Linux):**
```bash
curl -fsSL https://opencode.dev/install.sh | sh
```

4. **Add OpenCode to your PATH** (if not automatically added):
```bash
export PATH="$HOME/.local/bin:$PATH"  # For npm install
export PATH="$HOME/.opencode/bin:$PATH"  # For curl install
```

5. **Verify installation:**
```bash
opencode --version
```

## Configuration

OpenCode configuration files are stored in `~/.config/opencode/`:

- `opencode.json` - Main configuration
- `cli.json` - CLI-specific settings
- `service.json` - Service configuration
- `commands/` - Custom command definitions

### Loading Custom Commands

Custom commands should be placed in the `commands/` subdirectory alongside the default commands and will be automatically loaded.

## Command Format

Each command is a Markdown file (`*.md`) with a frontmatter section:

```yaml
---
description: Short description of what the command does
---
```

The rest of the file contains the command's documentation and implementation instructions.

## The `/interactive` Command

This folder contains the custom `/interactive` command that:

### Purpose

Configures interactive questioning preferences in your project's AGENTS.md file.

### How It Works

1. **Mandatory Questioning** - Before starting work, it asks you to select your preferred questioning frequency:
   - Everything - Ask about nearly every decision
   - Balanced - Ask about meaningful decisions and trade-offs
   - Major decisions only - Ask about significant architectural choices
   - Nothing - Disable interactive questioning

2. **No-Answer Fallback** - If you don't respond within the timeout, it assumes you're away and chooses the most reasonable option (defaults to "Balanced" in most cases).

3. **APTS your AGENTS.md** - Updates the project's `AGENTS.md` file with an "Interactive Questioning — HIGH PRIORITY" section that your OpenCode session will follow.

4. **Question Guidelines** - Implements the selected questioning frequency throughout the entire task.

### Usage

Type in your OpenCode session:

```
/interactive
```

This will start the interactive questionnaire to configure how often you want AI questions.

## Contributing

If you create custom commands:

1. Add them to the `commands/` subdirectory with proper frontmatter
2. Include clear documentation in the Markdown file
3. Keep descriptions concise and actionable
4. Test your command in an OpenCode session before sharing

## Project Structure

```
aislop/
├── commands/
│   └── interactive.md    # Custom command definitions
├── README.md             # This file
└── LICENSE              # License (optional)
```

## Resources

- [Official OpenCode Documentation](https://opencode.dev/docs)
- [OpenCode GitHub Repository](https://github.com/opencode-dev/opencode)
- [AGENTS.md Specification](https://opencode.dev/docs/configuration/agents.md)
- [Command Definition Guide](https://opencode.dev/docs/commands)

## License

This is a collection of custom OpenCode command definitions. License varies by command.
