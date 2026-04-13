# AI Coding Ideas

A collection of proposals for improving AI-assisted software development workflows.

Each idea includes prior art research, a concrete specification, and implementation guidance. These are opinionated proposals born from daily use of multi-agent coding environments — specifically [Conductor](https://conductor.com) running parallel Claude Code agents across 15+ workspaces.

## Ideas

| # | Title | Status | Summary |
|---|-------|--------|---------|
| [001](ideas/001-workspace-model-routing/) | Workspace-Aware Model Routing | Draft | Per-project model defaults + dynamic complexity assertions that suggest (not auto-switch) the right model tier |

## Philosophy

These ideas share a common thread:

1. **Developer agency over automation** — suggest, don't silently switch
2. **Declarative over imperative** — config files > code > manual switching
3. **Workspace-scoped over global** — what works for an infrastructure repo doesn't work for an NLP project
4. **Portable standards over single-tool plugins** — ideas should work across Claude Code, Cursor, Aider, and future tools

## Contributing

Have a related idea or implementation experience? Open an issue or PR. Especially welcome:
- Real-world cost data from model routing setups
- Edge cases where routing went wrong
- Integration examples with specific tools

## Author

**Franz Felberer** — Building multi-agent coding workflows with Conductor + Claude Code.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — Share and adapt with attribution.
