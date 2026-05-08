# build-dispatch

**Autonomous build orchestrator for [Claude Code](https://claude.com/claude-code).**

`build-dispatch` is a Claude Code plugin that turns a [beads](https://github.com/steveyegge/beads) epic into a finished pull request without supervision. It picks the next ready epic, dispatches a parallel **Tester -> Builder -> Validator -> Merger** pipeline per bead in isolated git worktrees, gates each merge with a typecheck, and ships one PR per epic.

You hand it an epic. You walk away. You come back to a PR.

---

## What you get

- **One skill** — `build-dispatch`. Triggered by phrases like *"pick up the next epic"*, *"start the build"*, *"run the build pipeline"*.
- **Four sub-agents** — `beads-tester`, `beads-builder`, `beads-validator`, `beads-merger`. Each is ephemeral, scoped to a single bead, and dispatched via `Task(...)`.
- **A TDD-first contract** — the Tester writes failing acceptance tests *before* the Builder runs. The Builder must make them pass without modifying tests. The Validator independently re-runs them and audits test quality. Only then does the Merger fold the bead into the epic build branch.
- **Quality gates** — incremental typecheck on every merge; full typecheck + lint + test on the assembled epic before the PR opens.

## Prerequisites

You need three things installed and working *before* this plugin will do anything useful:

1. **Claude Code** — [install it](https://docs.claude.com/en/docs/claude-code/overview) if you haven't.
2. **`bd` (beads) CLI** — system-wide install:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/steveyegge/beads/main/scripts/install.sh | bash
   ```
   Then in your project: `bd init`. See the [beads docs](https://github.com/steveyegge/beads) for setup, epic structure, and metadata fields the agents read (`testing.testFiles`, `testing.criteriaMapping`, `metadata.worktree`, `metadata.epicBuildBranch`).
3. **A project that supports `npm run typecheck`, `npm run lint`, and `npm run test`** — the Merger calls these by name. If your project uses different scripts, you'll need to fork the merger agent (or alias the scripts in `package.json`) until configurability lands. See [Known limitations](#known-limitations).

## Install

```
/plugin marketplace add cstaulbee/build-dispatch
/plugin install build-dispatch@cstaulbee-build-dispatch
```

The first command tells Claude Code that this GitHub repo is a marketplace it can discover plugins in. The second installs the plugin from that marketplace.

To update later: `/plugin update build-dispatch@cstaulbee-build-dispatch`.
To uninstall: `/plugin uninstall build-dispatch@cstaulbee-build-dispatch`.

## Quickstart

From zero to your first auto-shipped epic:

1. **Create your epic in beads.** It needs child beads with acceptance criteria, dependencies between beads (so the dispatcher knows the order), and clean spec text. If you're not sure your epic is ready, run a quality pass first — see the related [`epic-quality-pass`](#related-skills) skill.
2. **Open your project in Claude Code** with `build-dispatch` installed.
3. **Tell Claude:** *"pick up the next epic"*. The skill will find the highest-priority ready epic and start dispatching.
4. **Walk away.** Watch the progress log if you want, or check back later.
5. **Review the PR** when it lands on `main`.

## CLI flags

These can be passed via the skill prompt (e.g. *"start the build with --builders 3"*):

| Flag | Default | Description |
|------|---------|-------------|
| `--tdd` | `true` | Enable the TDD-first pipeline (Tester -> Builder -> Validator). Disable to skip the Tester stage. |
| `--abort-threshold` | `50` | Abort the epic if more than N% of resolved beads fail (0-100). |
| `--builders` | `5` | Max concurrent bead pipelines. |
| `--timeout` | `600000` | Per-stage timeout in milliseconds (default 10 min). |

## How it works

```
        ┌──────────────────────────────────────────────────┐
        │  build-dispatch skill (orchestrator state machine) │
        └──────────────────────────────────────────────────┘
                          │ Task(...)
       ┌──────────────────┼──────────────────┐
       ▼                  ▼                  ▼
  beads-tester      beads-builder      beads-validator
  (writes red       (turns red         (re-runs tests,
   acceptance        green, no test     audits quality)
   tests first)      edits)
                          │
                          ▼
                   beads-merger
                   (typecheck gate,
                    incremental merge
                    into build branch)
```

Per-bead lifecycle: a worktree is created from the epic build branch, the Tester commits failing tests, the Builder commits the implementation, the Validator confirms, and the Merger folds the worktree into the epic build branch. After all beads merge, a final quality gate runs and a PR opens.

The orchestrator itself never touches `git`, `npm`, or source files directly — that boundary is what makes it auditable. Every state-changing action goes through one of the four agents.

## Known limitations

- **`npm`-only.** The merger calls `npm run typecheck|lint|test`. Yarn / pnpm / bun / non-JS projects need an alias or a fork until script names are configurable.
- **Beads-only.** The skill reads work from `bd`. There is no adapter for GitHub Issues, Linear, etc.
- **Worktree-heavy.** Disk usage scales with `--builders`. Each bead gets its own worktree.
- **Opus-default agents.** The bundled agents specify `model: opus` in their frontmatter. Change to `sonnet` or `haiku` per agent if cost matters more than throughput.

## Related skills

- [`epic-quality-pass`](https://github.com/cstaulbee) — read-only audit that scores each bead on a 0-100 buildability rubric before you dispatch. Recommended companion.
- [`design-to-beads`](https://github.com/cstaulbee) — convert a PRD or design doc into a properly-shaped beads epic with dependencies wired up.

(Both will be packaged as separate plugins in time.)

## Contributing

Issues and PRs welcome. Please:
- Open an issue describing the problem before sending a large PR.
- Keep changes scoped — the four agents and the dispatcher have intentionally narrow contracts.
- Run the skill against a real beads epic before submitting; agent-contract regressions are the easiest way to break things subtly.

## License

MIT — see [LICENSE](LICENSE).
