---
name: crew-review
description: >
  Review the current changes in any git repo with a crew of parallel
  reviewer agents (correctness, security, conventions, regressions,
  boundaries, tests, email), then have a skeptic agent try to disprove every
  finding before it is reported. Use when the user says "crew review",
  "review my changes", "/crew-review", or wants a check before opening a PR.
---

# Crew Review

Parallel reviewers find problems. A separate skeptic pass tries to knock each one down. Only what survives is reported.

## 1. Collect the change

Arguments: optional `--base <ref>`, optional paths to limit the review.

Base, first that works:
1. `git merge-base HEAD @{upstream}` if the branch tracks a remote branch other than itself
2. `git merge-base HEAD origin/HEAD`
3. `git merge-base HEAD main`, then `master`

Gather:
- `git diff <base>` (committed and uncommitted, working tree vs base)
- `git ls-files --others --exclude-standard` and the content of those new files
- `git log --oneline <base>..HEAD` for intent

If nothing changed, say `Nothing to review.` and stop. If the diff is huge (thousands of lines), tell the user and suggest limiting by path, but continue unless they stop you.

Also list (paths only) the rule files reviewers should read: `CLAUDE.md`, `AGENTS.md`, `.claude/CLAUDE.md`, `CONTRIBUTING.md` at the root and in every changed directory's ancestors. Deduplicate symlinks.

## 2. Pick the crew

| Reviewer | Run when |
|---|---|
| `check-correctness` | always |
| `check-security` | always |
| `check-conventions` | always |
| `check-regressions` | always |
| `check-boundaries` | the diff adds imports, files, modules or touches a dependency manifest |
| `check-tests` | the diff changes logic (not only docs, config or copy) |
| `check-email` | a changed path looks like an email template |

For each reviewer, use the most specific agent available: one defined in the project's `.claude/agents/` with the same name, then a plugin-namespaced one (e.g. `agent-team:check-security`), then the user-level one.

## 3. Run the crew

Launch the chosen reviewers in one message, in parallel. Give each: the base ref, the diff (or the exact command to get it if it is large), the list of new files, the commit log, and the rule-file paths. Ask each to return its list in the format its definition describes.

## 4. Merge

- Put all findings in one list, tagged with the reviewer that found it.
- Merge findings about the same location and the same underlying problem. Keep the clearest wording and record every reviewer that raised it.

## 5. Skeptic pass

For each merged finding, launch a **haiku** general-purpose agent, all in parallel, with:

> You are a skeptic. Here is a code-review finding, the relevant diff hunk, and the repo path. Your job is to prove it wrong. Open the code, follow callers and guards, check whether the problem is handled elsewhere, whether the scenario can actually happen, and whether it concerns code this change touched. Return exactly one verdict: `CONFIRMED` (you tried and it holds), `PLAUSIBLE` (could not confirm or refute), or `REFUTED` (with the reason), plus one sentence of evidence.

Upgrade the verdict one level (REFUTED → PLAUSIBLE, PLAUSIBLE → CONFIRMED) only if two or more reviewers raised the finding independently and the skeptic's reason is weak.

## 6. Report

Drop `REFUTED` findings from the main report.

Group by severity: **High**, **Medium**, **Low**. Inside a group, `CONFIRMED` before `PLAUSIBLE`. Each line:

```
- [confirmed|plausible] `path:line` <title> (<reviewers>)
  <scenario or evidence, one or two sentences>
  Fix: <fix>
```

If nothing survives: `No issues found.`

End with a collapsed list of refuted findings so the user can audit the skeptic:

```
<details><summary>Refuted (N)</summary>

- `path:line` <title> (<reviewer>): <skeptic's reason>
</details>
```

## Rules

- Do not build, lint, typecheck or run tests. CI does that.
- No summary of what the change does, no praise. Findings only.
- Do not edit code. If the user asks for fixes afterwards, fix only what they pick.
