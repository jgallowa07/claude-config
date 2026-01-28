# Claude Code Configuration

My personal [Claude Code](https://claude.com/claude-code) configuration, including custom agents, slash commands, and statusline customization.

## What's Included

### Custom Agents (`agents/`)

Specialized AI agents that extend Claude Code's capabilities for specific domains:

- **math-pr-summarizer** - Creates mathematical summaries of statistical/computational content in pull requests
- **pdf-question-answerer** - Analyzes and extracts information from scientific PDFs
- **topic-sentence-stickler** - Improves paragraph structure in LaTeX documents
- **pdf-proof-reader** - Meticulous proofreading of PDF documents at the proof stage
- **clean-code-reviewer** - Expert code review focused on clean code principles
- **snakemake-pipeline-expert** - Expert guidance on Snakemake workflows and pipelines
- **scientific-tex-editor** - Expert scientific editing for LaTeX documents following the Matsen group's writing guidelines
- **code-smell-detector** - Gentle code smell detection with maintainability hints
- **tex-grammar-checker** - Meticulous grammar checking for LaTeX/TeX files
- **antipattern-scanner** - Scans code for architectural antipatterns
- **journal-submission-checker** - Prepares scientific manuscripts for journal submission
- **tex-verb-tense-checker** - Reviews LaTeX documents for verb tense consistency

### Custom Slash Commands (`commands/`)

Workflow automation commands:

- `/gh-issue [issue number]` - Implement a GitHub issue
- `/md-issue [spec file]` - Raise a markdown spec as an issue
- `/review-pr` - Review a pull request
- `/bug-report` - Create a bug report
- `/draft-card` - Draft a card/story
- `/enhancement` - Create an enhancement proposal
- `/rfc` - Create an RFC document

### Statusline (`statusline/`)

Custom statusline script that provides enhanced context monitoring:

- `ctx_monitor.js` - Custom statusline command for real-time context monitoring

### Settings (`settings.json`)

Base configuration file for Claude Code with:
- Statusline command integration
- Always-thinking mode enabled

## Installation

1. Clone this repository:
```bash
git clone https://github.com/jgallowa07/claude-config.git
cd claude-config
```

2. Copy the files to your `.claude/` directory:
```bash
# Copy all agents
cp -r agents/* ~/.claude/agents/

# Copy all commands
cp -r commands/* ~/.claude/commands/

# Copy statusline
cp -r statusline/* ~/.claude/statusline/

# Merge settings (be careful not to overwrite your existing settings)
# Review settings.json and manually merge what you need
```

## Usage

### Using Custom Agents

Agents are automatically available in Claude Code. They'll be invoked when their specialized capabilities are needed based on your prompts and the context of your work.

### Using Slash Commands

Simply type the command in Claude Code:
```
/gh-issue 123
```

This will expand the command and Claude will execute the workflow.

### Customizing

Feel free to:
- Modify agents to fit your workflow
- Add new slash commands
- Adjust the statusline script
- Customize settings to your preferences

## Requirements

- [Claude Code CLI](https://claude.com/claude-code)
- GitHub CLI (`gh`) for GitHub-related commands
- Node.js (for the statusline script)

## Contributing

Feel free to open issues or submit pull requests if you have suggestions for improvements or additional agents/commands.

## License

MIT

## Acknowledgments

- The scientific-tex-editor agent incorporates guidelines from the [Matsen group's writing guide](https://raw.githubusercontent.com/matsengrp/tex-template/refs/heads/main/misc/writing_with_erick.md)
