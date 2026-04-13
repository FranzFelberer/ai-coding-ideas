# CLAUDE.md Model Routing Template

> Copy the `## Model Routing` section below into your project's CLAUDE.md.
> Adjust the `model` field in your Project Profile to match your workspace type.

---

## Model Routing

This workspace uses cost-aware model routing. Check the Project Profile `model` field for the default.

**Model tiers:**
- `opus` — Deep reasoning, architecture, complex multi-file refactors, hard debugging (~$15/MTok)
- `sonnet` — Default for most coding work: features, fixes, reviews, tests (~$3/MTok)
- `haiku` — Scaffolding, formatting, lookups, repetitive edits, file creation (~$0.80/MTok)

**Dynamic assertion — silently evaluate on every message:**

Suggest upgrading to Opus when:
- Multi-file architectural reasoning (3+ interdependent files)
- Debugging spans 10+ turns without resolution
- System design, API design, or security-sensitive decisions
- User signals complexity ("tricky", "subtle", "complex")

Suggest downgrading to Sonnet/Haiku when:
- Single-file edits, config changes, formatting
- Boilerplate generation, scaffolding
- Simple lookups or "what does X do" questions
- Repetitive tasks (rename across files, add imports)

**How to suggest:**
- One line, non-blocking: "This looks straightforward — Sonnet handles this fine, want to switch?"
- Only suggest once per task. If declined, don't repeat.
- Never suggest during active implementation flow — wait for a natural pause.

---

## Example Project Profile

```markdown
## Project Profile
- **purpose**: Your project description
- **owner**: Your Name
- **tech**: Your tech stack
- **model**: sonnet
```
