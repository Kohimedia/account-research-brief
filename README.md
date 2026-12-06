# Account Research Brief

One-page, sourced pre-contact account brief for Malaysian B2B reps, separating public fact from inference and unknown.

## What it does

Reps reach a first call knowing a company name and little else. This skill produces a one-page,
sourced pre-contact brief on one account: what it does, how it likely makes money, what changed
recently, which roles matter, how well it fits the ICP, and what is unknown. It separates
public fact from inference from genuine unknown, so a rep never asserts what the company never
said.

## When to use

**Use when:**
- Preparing a first approach to a named account.
- A rep asks what to know before reaching out.
- Refreshing a stale account before renewal.
- Checking whether a company fits the ICP.

**Do not use when:**
- The user wants contacts or mobile numbers — refuse; point to lawful sourcing.
- A call is booked and an agenda is needed — use `discovery-call-prep`.
- The user wants the ICP itself — use `icp-builder`.
- The user wants post-call notes filed — use `call-notes-to-crm`.

Trigger phrases: "research this company for me", "brief me on this prospect", "what should I
know before I reach out", "buat ringkasan syarikat ini".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/account-research-brief` | `.claude/skills/account-research-brief` |
| OpenAI Codex | `~/.agents/skills/account-research-brief` | `.agents/skills/account-research-brief` |
| OpenCode | `~/.config/opencode/skills/account-research-brief` | `.opencode/skills/account-research-brief` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/account-research-brief.git ~/.claude/skills/account-research-brief
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/account-research-brief.git ~/.agents/skills/account-research-brief
```

Older Codex builds read `~/.codex/skills/account-research-brief` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/account-research-brief.git ~/.config/opencode/skills/account-research-brief
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Account Snapshot            [What it does, where, size signals — sourced]
## Why Now                     [Trigger, or "none visible", with source]
## Business Model (inferred)   [How it likely makes money — labelled]
## Buying Roles                | Role | Why it matters | Evidence |
## ICP Fit                     [Scored against criteria, with reasons]
## Open Questions              [Three or more things to verify]
## Sources & Confidence        [Each claim: fact / inference / unknown]
```

Worked example (fictional): *Seri Delima Foods Sdn Bhd* is a Klang frozen-food manufacturer
whose site lists three product lines and two distributors. Why now: its news page mentions a new
cold-chain facility (fact). Model: sells to retail and food-service distributors (inference).
Roles: operations director, plant manager, finance, justified by the careers page. Open
questions: their stock-reconciliation system, the cold-chain budget owner, and whether the new
facility changed reconciliation.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 95.5) on 2026-12-06.

## Regional notes

- Treat Sdn Bhd and Bhd only as public identification cues; do not assert registration status
  without checking SSM.
- Use RM and Malaysian clusters (Klang Valley, Penang, Johor Bahru) where relevant.
- Public research can surface named directors; keep to roles and public professional
  information and never build a contact list. PDPA applies to any personal data.
- Do not segment by protected characteristics.

**Portability notes (SEA):** registries, currency, and privacy law differ by country; keep the
method and swap the local references.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
