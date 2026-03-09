# PR Generator Skill

A Claude Code skill that generates well-structured Pull Requests following project templates and best practices.

## Installation

### Option 1: Personal Skills (Recommended)

Clone this repository to your personal skills folder:

```bash
git clone https://github.com/whatevertogo/pr-generator-skill.git ~/.claude/skills/pr-generator
```

### Option 2: Project Skills

Clone to your project's `.claude/skills/` directory:

```bash
git clone https://github.com/whatevertogo/pr-generator-skill.git .claude/skills/pr-generator
```

## Usage

### Direct Invocation

```
/pr-generator
```

### Automatic Activation

Claude will automatically invoke this skill when you ask:
- "create PR"
- "open PR"
- "submit PR"
- "create pull request"
- "open a pull request"
- "make a PR"

## Features

- **GitHub MCP Integration**: Prioritizes GitHub MCP tools for efficient PR creation
- **Template Support**: Automatically detects and uses project PR templates
- **Comprehensive Structure**: Generates PRs with:
  - PR Overview
  - Background/Motivation
  - Changes Made
  - Implementation Notes
  - Behavior Changes
  - Testing & Verification
  - Checklist

- **Git Information Extraction**: Automatically extracts:
  - Current branch name
  - Target branch
  - Commits in PR
  - Changed files
  - Related issues

## Example

```bash
# After completing your work on a feature branch
/pr-generator

# Or let Claude handle it automatically
"帮我创建一个 PR"
"create a pull request for my changes"
```

## License

MIT License
