# Valentine Data Challenge - Claude Code Instructions

This repository contains a progressive, narrative-driven demo of using Claude Code with Bauplan to build production-grade data pipelines with AI assistance.

## How to Use This Challenge

The `narration/` directory contains numbered markdown files that guide you through each iteration of the challenge. Each file represents a specific task or scenario that demonstrates a capability or workflow pattern.

### Running the Challenge

Follow the numbered markdown files in sequence:

1. Start with `00-introduction.md` to initialize the challenge scenario
2. Continue with subsequent files (`01-*.md`, `02-*.md`, etc.) in order
3. Each file contains:
   - An overview of the iteration's goal
   - A TODO list of tasks to complete
   - Context and instructions specific to that iteration

### Best Practices

- Work through the files sequentially - each iteration builds on the previous one
- Complete all TODO items in each file before moving to the next
- Use the provided TODO lists to track your progress
- The narration files serve as both instructions and documentation of the process

## Challenge Structure

```
vday-data-challenge-2026/
├── CLAUDE.md                    # This file - start here
├── README.md                    # Challenge overview and scenario description
├── narration/                   # Step-by-step narrative iterations
│   ├── 00-introduction.md       # Initialize the problematic scenario
│   ├── 01-*.md                  # Next iteration (TBD)
│   └── ...
├── lakehouse_workflow/          # Python scripts for lakehouse operations
└── challenged_pipeline/         # Bauplan data pipeline developed during the challenge
```

## Getting Started

This repository contains a demo that is narrated and described by markdown files in the `narration/` directory. Each numbered file represents a chapter that guides you through building production-grade data pipelines with Bauplan.

To run the demo:
1. Read the `README.md` for the full scenario context
2. Begin with `narration/00-introduction.md` to initialize the challenge scenario
3. Follow the TODO lists and instructions in each iteration file
4. Complete each iteration before moving to the next

Note: If a user asks to "start the Valentine Data Challenge story," this should be considered a request to start the demo by following the narrative iterations in the `narration/` directory.

## Bauplan Integration

This demo uses Bauplan as the data lakehouse platform. For general Bauplan usage patterns, workflows, and safety rules, see [BAUPLAN_PLAYBOOK.md](.claude/bauplan_reference/BAUPLAN_PLAYBOOK.md).

**Authentication**: When Python SDK or CLI are used, this demo attempts authentication in the following order:
1. Default profile from `~/.bauplan/config.yml`
2. `lake_agent` profile from `~/.bauplan/config.yml`
3. `BAUPLAN_API_KEY` environment variable

Environment variables can be customized and loaded using an env file (example provided as `.env.example`).

**Troubleshooting**: For authentication and other common issues, see [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

### Bauplan CLI

Check `.claude/bauplan_reference/cli.md` for CLI command usage.

When running Bauplan commands:

1. Use standard `bauplan` CLI commands
2. If CLI commands fail, use `uvx bauplan` (runs without the CLI globally installed)
   - First try without explicit profile (uses `default` profile): `uvx bauplan <command>`
   - If that fails, fallback to `lake_agent` profile: `uvx bauplan --profile lake_agent <command>`

### Bauplan SDK

When writing Python code that uses the Bauplan SDK:
- Check `https://docs.bauplanlabs.com/reference/bauplan` for API usage.
  - Ask for permission first.
  - Cache it in `.claude/bauplan_reference/sdk.md`


### Hard Safety Rules

From the Bauplan playbook, these rules are non-negotiable:

1. Never publish by writing directly on `main`. Use a user branch and merge to publish.
2. Never import data into `main`.
3. Before merging into `main`, run `bauplan branch diff main` and review changes.
4. Prefer `bauplan run --dry-run` during iteration (faster and safer).
5. When handling external API keys, do not hardcode them in code or commit them.
