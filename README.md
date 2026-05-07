# thorough-review

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Stars](https://img.shields.io/github/stars/ajmalhassan/thorough-review)
[![Install with skills CLI](https://img.shields.io/badge/install-npx%20skills%20add-brightgreen)](https://skills.sh)

**Stop posting phantom bugs.**

Built out of frustration: I kept watching reviews ship findings that were wrong, fix snippets that didn't actually work, and confident assertions about library behavior pulled from memory.

So I turned my review discipline into a **Claude Code skill** that runs a five-phase, evidence-backed review on PRs, branches, or diffs — with **mandatory file:line citations**, **executed fix snippets**, and a **Verification Log** of every hypothesis checked or dropped.

Built for high-stakes PRs: security, infra, payments, migrations, auth, shared libraries.

## Quick Install (recommended)

```bash
npx skills add ajmalhassan/thorough-review
```

<details>
<summary>Other install methods</summary>

Clone into skills directory:

```bash
git clone https://github.com/ajmalhassan/thorough-review.git ~/.claude/skills/thorough-review
```

Or copy just the skill file:

```bash
mkdir -p ~/.claude/skills/thorough-review
cp SKILL.md ~/.claude/skills/thorough-review/
```

</details>

## Why I built this

The most expensive review failure isn't missing a bug — it's posting a finding that's wrong. The author spends an hour chasing a phantom, comes back with "this doesn't reproduce", and now nobody trusts the rest of the review.

The second most expensive failure is the fix snippet that looks plausible but doesn't actually work. Shell one-liners that break on whitespace, regexes that don't match, config tweaks that flip the wrong key. The author copies it, ships it, and the bug comes back wearing a hat.

Both failures share a root cause: claims about adjacent behavior — what a flag does, what a function returns, how a shell idiom expands — get treated as facts when they're actually hypotheses. This skill makes that distinction structural: hypotheses don't reach the final report unless they've been verified, and the verification is logged so a re-reviewer can reproduce it.

## What It Enforces

| # | Phase | Discipline |
|---|-------|------------|
| 1 | Scope & context | Read the PR description in full; tag files by review depth; one-sentence intent |
| 2 | Read in context | Minimum 20 lines of context around every changed file; diff-only review banned |
| 3 | Findings (tagged) | Every candidate gets `[verified]` or `[hypothesis]`; hypotheses are not findings |
| 4 | Verification gate | Promote or drop every hypothesis; **fix snippets must be executed**; subagents for parallel checks |
| 5 | Self-validation | Adversarial re-read as the PR author; drop hedged severity, restated evidence, scope creep |

Plus required verifications by change type (shell, library/framework, migrations, API, tests, auth/security) and a mandatory Verification Log so reviews are auditable.

## Example Output

```
# Review: Add --strict config flag (#412)

## Verdict
APPROVE WITH CHANGES

## Findings

### Major
1. **[src/config.ts:142] Conflicting flags silently no-op**
   When both --strict and --legacy-mode are set, the loader returns early
   without applying either; users get neither behavior with no warning.
   Evidence: src/config.ts:142-160 (read in Phase 2);
     `rg "strict.*legacy|legacy.*strict" tests/` returned 0 matches.
   Suggested fix: either error on the combination or document precedence
   explicitly. (No code snippet posted — the fix is a design choice.)

### Notes
- [unverified] Possible perf regression on large config files; would need
  a benchmark to confirm. Not blocking.

## Verification Log
- "--strict may break existing configs" → dropped: flag default is `false`
  (verified via --help output); 4 callers grepped, none opt in.
- "Conflicting --strict + --legacy-mode" → verified: src/config.ts:142-160
  shows early return; zero test coverage of the combination.

## Out of scope
- Pre-existing TODO in config.ts:88 about deprecated `legacy-mode` removal.
```

Two things to notice: the dropped hypothesis still appears in the Verification Log (so future re-readers can tell it was considered, not overlooked), and the surviving finding's Evidence is reproducible — anyone with the repo can re-run the grep and re-read the lines.

## Usage

Invoke directly:

```
/thorough-review
```

Or describe what you need:

```
Run a thorough review on PR #412
Review this branch against main
Audit the diff for the auth migration
```

Works on GitHub PRs (`gh pr view`), GitLab MRs (`glab mr view`), or local branches (`git diff <base>...HEAD`).

## When to use vs. skip

**Use when:** the change touches infra, security, payments, data migrations, auth, or a shared library — anywhere a wrong finding wastes author time on a phantom bug, or a missed bug ships.

**Skip when:** you want a quick gut-check, exploratory thoughts, or feedback on style-only/generated/mechanical changes — use a lighter `/review` for those.

## Tested With

- Claude Code (primary)
- Any tool with Bash, Read, Grep, and (optionally) Agent dispatch

## Complementary Skills

| Skill | What it adds |
|------|-------------|
| [audit-agents](https://github.com/ajmalhassan/audit-agents) | Audits the agent definitions doing the reviewing — same evidence discipline, applied upstream |
| `find-docs` (or any docs-lookup skill) | Verifies library/API/flag claims against current docs instead of model memory |
| `review-gitlab-mr` | Posts the resulting findings as inline MR comments on GitLab |
| `superpowers:verification-before-completion` | Same evidence-before-assertions principle applied to one's own work |

## Contributing

PRs welcome — especially failure-mode counters, new change-type verification blocks, or worked examples.

## License

MIT
