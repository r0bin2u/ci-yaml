# ci-yaml

A [Claude Code Skill](https://agentskills.io/) that generates and audits GitHub Actions workflow YAML files for Python and Node.js projects.

Drop into Claude Code, ask *"review my CI workflow"* or *"create a CI for this project"*, and Claude applies a curated 30-rule audit covering security, performance, correctness, and maintenance — citing the specific rule, the offending line, and the concrete fix for each finding.

Companion to runtime-debugging skills like [`steeef/claude-skill-github-actions`](https://github.com/steeef/claude-skill-github-actions): that one reads `gh run` logs to debug failed workflows; this one operates on the YAML source.

## What it does

| Mode | Triggered by | Output |
|------|--------------|--------|
| **Generate** | "create/scaffold a CI workflow" | A complete `.github/workflows/ci.yml` matched to your project's package manager and version-support range |
| **Audit** | "review/audit/improve my CI workflow" | A prioritized findings list with rule IDs (`GHA-SEC-01`, `GHA-PERF-03`, …), excerpts, and a combined fix diff |

Detects: Python with `uv` / `pip` / `poetry`; Node.js with `npm` / `pnpm` / `yarn`. Falls back to audit-only for Rust/Go/Java workflows.

## Sample audit run

Input: [`examples/before-bad.yml`](examples/before-bad.yml) — a 17-line workflow that trips 11 rules.

Output (abridged):

```
# CI Audit Report — 11 findings

## Critical (2)
1. [GHA-SEC-02] Missing permissions block — line 1
2. [GHA-SEC-03] Shell injection via PR title interpolation — line 17

## High (4)
3. [GHA-COR-01] actions/checkout@v3 deprecated — line 11
4. [GHA-COR-01] actions/setup-python@v4 deprecated — line 12
5. [GHA-PERF-01] No dependency cache — line 15
6. [GHA-PERF-03] Missing concurrency block — line 1
7. [GHA-PERF-04] No timeout-minutes — line 6

## Medium (3)
8. [GHA-SEC-06] runs-on: ubuntu-latest — line 6
9. [GHA-COR-03] Implicit fail-fast: true — line 8
10. [GHA-PERF-05] Tests run on docs-only changes — line 4

## Low (1)
11. [GHA-COR-06] Lint and test chained with && — line 16
```

The end state matches [`examples/after-good.yml`](examples/after-good.yml) — clean against every rule.

## Install

### Personal (all your projects)

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/r0bin2u/ci-yaml ~/.claude/skills/ci-yaml
```

### Per-project (committed to repo)

```bash
mkdir -p .claude/skills
git clone https://github.com/r0bin2u/ci-yaml .claude/skills/ci-yaml
```

After install, restart Claude Code (or any client that reads skills from `.claude/skills/`). The skill activates automatically when the user's request matches the trigger keywords.

### Via Claude Code plugin marketplace

Once merged into [`anthropics/skills`](https://github.com/anthropics/skills), `ci-yaml` will be installable directly:

```
/plugin marketplace add anthropics/skills
/plugin install example-skills@anthropic-agent-skills
```

## Skill structure

```
ci-yaml/
├── SKILL.md                     Entry point Claude reads on activation
├── references/
│   ├── checklist.md             30+ rules, stable IDs, severity, fix examples
│   └── templates/
│       ├── python-uv.yml        Substitution-ready scaffold
│       ├── python-pip.yml
│       └── node.yml
└── examples/
    ├── before-bad.yml           Mediocre workflow (trips 11 rules)
    └── after-good.yml           Audit-clean rewrite of the same workflow
```

References and templates are intentionally **not** loaded into Claude's context until needed — only `SKILL.md` is loaded on activation. This keeps token cost low until a specific rule citation or template is required.

## Rule categories

| Prefix | Category | Examples |
|--------|----------|----------|
| `GHA-SEC-*` | Security | Action SHA pinning, permissions block, secrets in shell, `pull_request_target` misuse |
| `GHA-PERF-*` | Performance / cost | Cache misses, runaway timeouts, missing concurrency cancellation, docs-only triggers |
| `GHA-COR-*` | Correctness | Deprecated action versions, deprecated workflow commands, default `fail-fast` on matrix |
| `GHA-MNT-*` | Maintenance | Dependabot for actions, file naming, duplicated jobs |

See [`references/checklist.md`](references/checklist.md) for the full list with rationale and fix code.

## Out of scope (v0.1.0)

- Workflow runtime debugging (use [`steeef/claude-skill-github-actions`](https://github.com/steeef/claude-skill-github-actions))
- GitLab CI / Circle CI / Buildkite YAML (GitHub Actions only)
- Composite actions and reusable workflow authoring
- Self-hosted runners

Audit mode still works on any GitHub Actions YAML — Rust, Go, Java workflows can be reviewed even though there's no native template yet.

## Contributing

Issues and PRs welcome. Particularly useful contributions:

- New rules with stable IDs and at least one real-world repo where they would have caught a bug
- New stack templates (Rust, Go, Java) with substitution placeholders
- Translations of `SKILL.md` into other languages

Each new rule should include a *Why* section grounded in a concrete failure mode, not a stylistic preference.

## License

[Apache-2.0](LICENSE) — same license as Anthropic's official skills.
