# agent-team

Claude Code agents for any repo and any stack. Each agent first learns the project from its `CLAUDE.md` / `AGENTS.md`, manifests and neighbouring code, then works the way that project already does.

## `/crew-review`

A review in two passes:

1. **Crew**: reviewers run in parallel on your changes.
2. **Skeptic**: for every finding, a cheap Haiku agent tries to prove it wrong. Each finding gets `CONFIRMED`, `PLAUSIBLE` or `REFUTED`. Refuted ones leave the report and go into a collapsed list, so you can check what the skeptic threw out.

| Reviewer | Model | Looks for | Runs |
|---|---|---|---|
| `check-correctness` | sonnet | Bugs it can back with a concrete failing input or state | always |
| `check-security` | opus | Untrusted input reaching dangerous sinks, missing authn/authz on new entry points, secrets, data exposure | always |
| `check-conventions` | sonnet | Breaks of written project rules, of promises made in comments, and of consistent local patterns | always |
| `check-regressions` | haiku | Undone fixes (via git history) and callers the change forgot to update | always |
| `check-boundaries` | sonnet | Wrong layer, cross-module imports, cycles, duplicated helpers, manifest/lockfile problems | when imports, files or manifests change |
| `check-tests` | sonnet | Changed logic with no test, tests that would pass without the change, over-mocking, flakiness | when logic changes |
| `check-email` | sonnet | Email HTML/CSS that breaks in Outlook, Gmail and other mail clients | when templates change |

Findings are grouped by High / Medium / Low, with `path:line` and a fix. The skill does not build, lint or run tests (CI does that), writes no praise, and edits nothing unless you ask.

```
/crew-review
/crew-review --base develop
/crew-review src/billing
```

## Other agents

| Agent | Model | For |
|---|---|---|
| `integration-planner` | opus | Planning a third-party API/SDK integration from current vendor docs, including failure handling. Plans only. |
| `schema-planner` | opus | Tables, constraints, indexes, RLS/policies, safe migrations, backfills, slow queries. Plans only. |
| `ui-builder` | sonnet | Screens and components built from the project's own component library and tokens, with all states, mobile and a11y |
| `design-debt-auditor` | sonnet | Read-only report of hardcoded design values, near-duplicates, duplicate components and library drift |
| `refactor-scripter` | sonnet | Large mechanical changes done by a committed script and verified afterwards |

Call them by name ("use schema-planner to design the invoices table") or let Claude choose them from their descriptions.

## Install

### Plugin

```
/plugin marketplace add gazu1986/claude-code-agent-team
/plugin install agent-team@agent-team
```

Plugin agents are namespaced, e.g. `agent-team:check-security`.

### Manual

```bash
git clone https://github.com/gazu1986/claude-code-agent-team.git
```

```bash
cp claude-code-agent-team/agents/*.md ~/.claude/agents/ && cp -R claude-code-agent-team/skills/crew-review ~/.claude/skills/
```

## Project overrides

To use your own version of a reviewer in one project, add `.claude/agents/check-security.md` (or any other reviewer name) there. `/crew-review` uses the project's agent first, then the plugin's, then the one in `~/.claude/agents`.

## Cost

A full run can start up to 7 reviewers, one of them on Opus, plus one Haiku skeptic per finding. To make it cheaper, change `model:` in an agent's frontmatter.

## License

MIT
