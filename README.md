# Pipeline Hygiene Review

Recurring pipeline hygiene audit that scores CRM records and assigns fixes to owners.

## What it does

A pipeline looks healthy until you inspect it: deals with no next step, close dates that slipped
three times, stages that do not match the buyer's reality, and blank amounts. The forecast is then
built on records nobody trusts. This skill runs a **recurring audit** and produces a hygiene
scorecard plus a fix list with owners. It exists because cleanup is usually a one-off panic before
a board meeting; hygiene is the steady discipline that keeps the pipeline trustworthy between
cleanups.

## When to use

**Use when:**
- A weekly or fortnightly pipeline meeting needs a hygiene check.
- Deals are stalling and close dates keep moving.
- Required fields are missing before a forecast call.
- Stage definitions are being ignored across reps.
- A manager wants a consistent hygiene score over time.

**Do not use when:**
- The problem is one-off duplicate or field repair. Use `crm-data-cleanup`.
- The user wants the weekly narrative on performance. Use `weekly-gtm-report-card`.
- The user wants a dashboard built. Use `funnel-dashboard-spec`.
- The user wants a root-cause diagnosis of the whole GTM system. Use `gtm-systems-audit`.

Trigger phrases: "review our pipeline", "why is the forecast wrong", "check deal hygiene", "our
pipeline review", "which deals are stale".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/pipeline-hygiene-review` | `.claude/skills/pipeline-hygiene-review` |
| OpenAI Codex | `~/.agents/skills/pipeline-hygiene-review` | `.agents/skills/pipeline-hygiene-review` |
| OpenCode | `~/.config/opencode/skills/pipeline-hygiene-review` | `.opencode/skills/pipeline-hygiene-review` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/pipeline-hygiene-review.git ~/.claude/skills/pipeline-hygiene-review
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/pipeline-hygiene-review.git ~/.agents/skills/pipeline-hygiene-review
```

Older Codex builds read `~/.codex/skills/pipeline-hygiene-review` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/pipeline-hygiene-review.git ~/.config/opencode/skills/pipeline-hygiene-review
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

A hygiene pack with labelled sections:

```
## Hygiene Summary
## Scorecard by Owner
## Stale Deals
## Missing Fields
## Stage Discipline
## Close-Date Slippage
## Fix List
## Trend
```

Worked example (fictional, illustrative): **Rezeki Digital Sdn Bhd**, a fictional Johor Bahru
software house, reviews its pipeline before a forecast call.

| Deal | Stage | Issue | Owner | Action |
|---|---|---|---|---|
| Delta Foods | Proposal | no activity beyond threshold | Aina | re-engage or downgrade |
| Kawan Logistics | Negotiation | close date slipped twice | Ravi | confirm buyer timeline |
| Seri Murni | Discovery | amount blank | Aina | fill amount or mark unknown |

The scorecard shows completeness and staleness by rep; the trend compares to the prior review.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 88.8) on 2026-12-06.

## Regional notes

Malaysia-first: use Malaysian sales cycles and public-holiday awareness when judging staleness, and
RM for amounts. A quiet week during a major holiday is not automatically stale.

PDPA: audit aggregated records, minimise personal data in the report, and do not export sensitive
personal data. Redact names where the report is shared widely; never enrich records to fill gaps.

**Portability notes (SEA):** working weeks, holidays, and data-protection law change by country;
keep the checks and swap local references.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
