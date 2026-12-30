# Working in xrl/agents

**Read the guide for the task, not the whole library.** Links are navigation,
not automatic imports. If a required guide is unavailable, stop that action.

## Read before acting

| Task | Guide |
|---|---|
| Code or API design/review | [CODE_DESIGN_RULES.md](CODE_DESIGN_RULES.md) |
| Writing or reviewing Rust, in any project | [RUST_STYLE.md](RUST_STYLE.md), beside the design rules |
| Builds, releases, GitOps, worktree conventions, multi-PR and multi-agent campaigns | [LAWS.md](LAWS.md) |
| Host Cargo, compiler cache, target cleanup | [RUST_AGENT_RULES.md](RUST_AGENT_RULES.md) |
| Writing a prompt for a GPT executor (`codex exec`, Codex Cloud) | [steering/GPT.md](steering/GPT.md): one line reading it at a pinned SHA, first line quoted back; the brief leaves out what it already says |
| Local-host rules: secrets, checkouts, worktrees, browsers (local hosts only; cloud agents skip) | [HOST.md](HOST.md) |
| Worktree/cache architecture, cache diagnosis and verification | [RUST_WORKTREES.md](RUST_WORKTREES.md) |
| Measurements or past rollout decisions | [RUST_CACHE_HISTORY.md](RUST_CACHE_HISTORY.md) |
| Offloading decided work to GPT | official Codex: `codex exec` locally, Codex Cloud for cloud tasks ([codex-cloud](skills/codex-cloud/SKILL.md)); never pi |
| Stress-testing a plan before the owner reviews it (post-landing failure timelines) | [future-tabletop](skills/future-tabletop/SKILL.md) |
| GitHub Actions minutes: spend, minutes per merged PR, waste, month-end projection | [ci_accounting.py](tools/github-ci-accounting/scripts/ci_accounting.py), `--help` |
| Scripted browsing: flows, click traces, yield-to-agent | [browse-flows](skills/browse-flows/SKILL.md) |

## Agent and model evaluations

- When Xavier says “eval” for agent/model behavior, he means **use Harbor**.
  Use Harbor for comparisons of models, prompts, tools and agent configurations;
  do not substitute an ad hoc runner or another harness without asking.
- This selects the evaluation harness, not permission to launch paid trials,
  delegate work, install tools or deploy changes. Software performance benchmarks
  are a separate task, not agent/model evals.

## Tests

- One fake per seam; do not add a second stand-in for a dependency a fake already covers.
- No new string-contains telemetry asserts: assert the structured field.

## Review checklist

- Delete before add: could this change remove code, text or a rule instead of adding one?
- Automation is code; agents only adjudicate. No agent does hook-like work: watching, polling or reporting on a schedule or threshold ([LAWS.md §60](LAWS.md#60-separate-judgement-from-mechanics)).

## Authority and upkeep

- The `shell checks` CI job runs `bash -n` and ShellCheck at warning severity or above on every tracked shell script.

- kache is standard. Current host rules outrank historical recipes.
- Docs do not authorize builds, deployment, delegation, or configuration changes.
- Preserve safety constraints, named exceptions, rule IDs, and receipt dates.
- Edit canonical policy, not a local mirror. Host-rule edits require synchronized
  adapters; moving other documents does not authorize global instruction changes.
- Keep history out of operational guides. Link to evidence instead of repeating it. Each `HISTORY.md` is optional incident evidence, not a standing rule; no task needs it first.
- Validate local links/anchors and `git diff --check`; report checks actually run.
