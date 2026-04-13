# Idea 001: Workspace-Aware Model Routing

> **Status:** Draft
> **Author:** Franz Felberer
> **Date:** 2026-04-13
> **Tags:** cost-optimization, model-selection, multi-agent, developer-experience

## The Problem

AI coding assistants default to a single model for everything. Running Claude Opus on every workspace — whether you're editing meeting notes or debugging a distributed system — wastes 70-80% of your budget on tasks that don't need frontier reasoning.

Existing model routers (RouteLLM, claude-code-router, NadirClaw) solve this at the **prompt level** with global config. They ask: *"Is this prompt complex?"* But the better question is: *"What kind of project is this, and what phase of work am I in?"*

A meeting notes repo doesn't suddenly need Opus because someone wrote a long prompt. An NLP project doesn't need Haiku just because the current message is short.

## The Proposal

**Workspace-aware model routing** — a declarative config that lives *in the project*, combining:

1. **Static workspace defaults** — each project declares its preferred model tier based on its nature
2. **Dynamic task assertions** — a lightweight per-message check that suggests (never silently switches) upgrading or downgrading based on task complexity signals

### Key Design Principles

- **Suggest, don't switch** — developer stays in control. No silent quality degradation.
- **Project-scoped config** — lives in the repo (version-controlled, shareable), not a global setting
- **Signals over classifiers** — uses observable task properties, not a separate ML model

## Specification

### Static Layer: Project Model Config

Add a `model` field to your project's configuration file (e.g., `CLAUDE.md`, `.cursor/settings.json`, `.aider.conf.yml`):

```yaml
# Example: CLAUDE.md Project Profile
- model: sonnet        # Default model for this workspace
- model_escalate: opus # Model to suggest for complex tasks
- model_budget: haiku  # Model to suggest for simple tasks
```

**Suggested defaults by project type:**

| Project Type | Default | Examples |
|-------------|---------|----------|
| Infrastructure / DevOps | sonnet | Docker configs, CI/CD, server setup |
| Standard app development | sonnet | Web apps, APIs, CRUD, integrations |
| Docs / notes / config-only | haiku | Meeting notes, markdown repos, config repos |
| ML / NLP / multi-domain | opus | Real-time NLP, cross-domain systems |
| Simple utilities / scripts | haiku | One-off scripts, formatters, simple CLIs |

### Dynamic Layer: Task Complexity Assertion

On each message, silently evaluate complexity signals:

**Escalation signals** (suggest upgrading):
| Signal | Detection Method |
|--------|-----------------|
| Multi-file architecture | 3+ files with cross-references in discussion |
| Deep debugging | 10+ turns without resolution |
| Security-sensitive decisions | Auth, crypto, permissions in context |
| System design | API design, data model, service boundaries |
| User signals complexity | Words like "tricky", "subtle", "complex", "architectural" |

**De-escalation signals** (suggest downgrading):
| Signal | Detection Method |
|--------|-----------------|
| Single-file edits | Only one file referenced |
| Config/formatting | File extensions: `.yml`, `.json`, `.md`, `.toml` |
| Boilerplate/scaffolding | "Create a new...", "Add boilerplate for..." |
| Simple lookups | "What does X do?", "Where is Y defined?" |
| Repetitive operations | Same edit pattern across multiple files |

**Suggestion UX:**

```
# Escalation (one line, non-blocking)
"This debugging session is getting deep — might be worth switching to Opus."

# De-escalation
"We've been on Opus for a while doing config edits — Sonnet handles this fine."
```

Rules:
- Suggest **once per task**, not every message
- Never suggest during **active implementation flow** — wait for a natural pause
- If user ignores or declines, **don't repeat**
- Suggestion is informational — the user triggers the actual switch

### Cost Awareness Layer (Optional)

Track approximate token spend per workspace to enable budget-aware suggestions:

```yaml
# Optional budget config
- model_budget_alert: 100000  # Alert after 100K tokens on opus in this workspace
- model_budget_period: session # Reset per session (or: daily, weekly)
```

## Prior Art

### What Exists Today

| Tool | Scope | Routing Method | Workspace-Aware? |
|------|-------|----------------|-------------------|
| [musistudio/claude-code-router](https://github.com/musistudio/claude-code-router) (32K stars) | Claude Code proxy | 4 task slots (default/background/think/longContext) | No — global config |
| [NadirClaw](https://github.com/NadirRouter/NadirClaw) | Multi-tool proxy | DistilBERT complexity classifier (~10ms) | No — global config |
| [RouteLLM](https://github.com/lm-sys/RouteLLM) (LMSYS) | OpenAI-compatible proxy | Preference-data-trained binary classifier | No — global config |
| [9router](https://github.com/decolua/9router) | Multi-provider proxy | Tiered fallback (subscription > cheap > free) | No — global config |
| Claude Code native `/model` | Built-in | Manual switching + Opus-for-plan-mode | No — per-session |
| [Continue.dev](https://docs.continue.dev) | IDE extension | Per-role config (chat/autocomplete/edit) | Partially — per config file |
| GitHub Copilot Auto Model | Built-in (preview) | Undocumented per-request selection | No — opaque |
| [CrewAI](https://docs.crewai.com) | Agent framework | Per-agent `llm` parameter in code | No — per-agent, not per-project |

### The Gap

Every existing tool routes at the **prompt level** with **global config**. None combines:
1. Per-project config file (version-controlled, shareable)
2. Task-phase detection (not just prompt complexity)
3. Suggestion UX (not silent switching)

### Academic References

| Paper | Venue | Key Contribution |
|-------|-------|-----------------|
| [RouteLLM](https://arxiv.org/abs/2406.18665) | COLM 2025 | Binary strong/weak routing via preference data. 85% cost reduction. |
| [CoDyn](https://openreview.net/forum?id=0ox03jE6jb) | ICLR 2025 | Coding-task-specific routing. 43% cost savings. Task type + token count signals. |
| [Triage](https://arxiv.org/abs/2604.07494) | April 2026 | Routes SWE tasks via code health/maintainability signals. |
| [MasRouter](https://arxiv.org/abs/2502.11133) | ACL 2025 | Multi-agent system routing. 52% overhead reduction on HumanEval. |

### Community Demand

- [anthropics/claude-code#41631](https://github.com/anthropics/claude-code/issues/41631) — "Declarative phase-based model routing via CLAUDE.md" (open, no response)
- [anthropics/claude-code#29612](https://github.com/anthropics/claude-code/issues/29612) — "Flexible plan/execute model pairing" (open, community-driven)
- [Boris Cherny (Claude Code creator)](https://www.threads.com/@boris_cherny/post/DNTYPVMJpPs/) — Uses Opus for planning, Sonnet for execution, manually
- Community heuristic on r/ClaudeAI and r/CursorAI: "Haiku for setup, Sonnet for builds, Opus for reviews"

## Implementation Paths

### Path 1: CLAUDE.md Instruction (Zero infrastructure)

Add the routing assertion as plain-text instructions in your project's `CLAUDE.md`. The AI agent follows them as behavioral guidelines. No proxy needed.

**Pros:** Works today, no setup, version-controlled
**Cons:** Advisory only — agent may not always follow, no enforcement

See [claude-md-example.md](claude-md-example.md) for a ready-to-use template.

### Path 2: Proxy with Per-Project Config (Medium effort)

Extend an existing proxy (claude-code-router or NadirClaw) to read a `.model-routing.json` from the current working directory, falling back to global config.

**Pros:** Enforced routing, measurable cost tracking
**Cons:** Requires running a proxy, adds latency

### Path 3: Native Tool Integration (Ideal, requires vendor support)

Claude Code, Cursor, or Aider natively reads a `model` field from project config and applies it as the session default, with built-in complexity assertions.

**Pros:** Seamless UX, no proxy, first-class support
**Cons:** Requires vendor adoption — see open issues above

## Real-World Example

My setup: 16 workspaces in Conductor running parallel Claude Code agents.

| Category | Count | Model | Monthly Cost Estimate |
|----------|-------|-------|-----------------------|
| Standard dev (APIs, features) | 10 | Sonnet | ~$60 (vs ~$300 on Opus) |
| Lightweight (docs, config, notes) | 4 | Haiku | ~$3 (vs ~$60 on Opus) |
| Complex (NLP, multi-domain) | 1 | Opus | ~$30 |
| Meta/config (this repo) | 1 | Sonnet | ~$6 (vs ~$30 on Opus) |
| **Total** | **16** | **Mixed** | **~$99 (vs ~$390 all-Opus)** |

**Estimated savings: ~75%** with dynamic assertions catching the 10-15% of Sonnet tasks that genuinely need Opus escalation.

## What's Next

- [ ] Publish CLAUDE.md template (Path 1) — works today
- [ ] Propose `.model-routing.json` schema as a portable standard
- [ ] Open PR against musistudio/claude-code-router for per-directory config support
- [ ] Contribute to anthropics/claude-code#41631 with this specification
- [ ] Collect real-world cost data from adopters

## Discussion

Have thoughts? Open an issue or find me on:
- GitHub: [@FranzFelberer](https://github.com/FranzFelberer)
- The idea thread: [anthropics/claude-code#41631](https://github.com/anthropics/claude-code/issues/41631)
