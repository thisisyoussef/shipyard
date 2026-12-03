# Shipyard

[![Shipyard CI](https://github.com/thisisyoussef/shipyard/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thisisyoussef/shipyard/actions/workflows/ci.yml)

A coding agent can edit a repository and still leave the operator guessing what changed, what passed, and where to restart after a failure. Shipyard is a TypeScript and LangGraph agent built to make those answers inspectable. It saves sessions and handoffs alongside the target, checks edits before reporting results, and shows diffs and command output in a browser workbench. [Runtime architecture](shipyard/docs/architecture/README.md)

## Demo

The hosted app is down. The recorded rebuild log shows what the agent did, where it stopped, and how the operator resumed it after a provider timeout. [Recorded run log](shipyard/docs/submissions/ship-rebuild/ship-rebuild-log.md#intervention-log)

## Architecture

```mermaid
flowchart TD
    CLI["Terminal REPL"] --> Router["Shared turn routing"]
    UI["React workbench"] <-->|HTTP and WebSocket| Server["Node UI server"]
    Server --> Router
    Router --> TargetManager["Target selection"]
    Router --> Queue["Planning and task queue"]
    Router --> Triage["LangGraph triage"]
    Queue -->|Next task| Triage
    Triage --> Plan["Plan"]
    Plan --> Act["Act: direct edit or model tool loop"]
    Act --> Tools["Typed tools"]
    Tools --> Target["Target repository"]
    Act --> Verify["Verify: file, command, or browser checks"]
    Verify -->|Failure| Recover["Restore checkpoint when available"]
    Recover -->|Retry| Plan
    Recover -->|Retry limit reached| Response["Report result"]
    Verify -->|Pass| Response
    Response --> State["Target-local sessions, handoffs, and JSONL traces"]
    State -->|Resume| Router
    State -.->|Trace export| LangSmith["Optional LangSmith"]
```

The CLI and workbench share the same execution engine. The browser workbench streams tool activity and exposes the saved session, file diffs, and command output. [Turn executor](shipyard/src/engine/turn.ts) · [Graph implementation](shipyard/src/engine/graph.ts) · [Workbench](shipyard/ui/README.md)

## Evals and results

| Evidence | Result |
| --- | --- |
| [Rebuild intervention log](shipyard/docs/submissions/ship-rebuild/ship-rebuild-log.md#intervention-log) | The loop stopped after 40 cycles with a timeout and connection error. The operator resumed from the persisted handoff. Repeated failures on the Team story caused a checkpoint restore and required the operator to redirect the work. |
| [Rebuild analysis](shipyard/docs/submissions/ship-rebuild/comparative-analysis.md#performance-benchmarks) | The generated target produced a partial Ship UI. Its Vite bundle built, but the strict TypeScript build failed. |
| [Evaluator calibration fixtures](shipyard/tests/fixtures/evaluator-calibration.ts) | The fixtures check three verdicts. A required command failure or a browser console failure fails verification. An inapplicable browser check preserves a passing command result. |
| [Graph tests](shipyard/tests/graph-runtime.test.ts) and [handoff tests](shipyard/tests/handoff-artifacts.test.ts) | Automated cases cover checkpoint restore and retry, saved handoff resume, continuation limits, and corrupted handoff recovery. |

## Run locally

Use Node.js 20.20.2 and pnpm 10.33.0 to match CI. Install Git and ripgrep (`rg`), then run the setup from the repository root.

```sh
pnpm --dir shipyard install --frozen-lockfile
pnpm --dir shipyard test-target:init
pnpm --dir shipyard build
```

For live model turns, copy [the environment template](shipyard/.env.example) to `shipyard/.env` and set `ANTHROPIC_API_KEY`. For OpenAI, set `SHIPYARD_MODEL_PROVIDER=openai` and `OPENAI_API_KEY`.

```sh
pnpm --dir shipyard test-target:cli
# Or open the URL printed by the browser workbench.
pnpm --dir shipyard test-target:ui
```

Both commands use the included tic-tac-toe scaffold. Try `Create a playable tic-tac-toe page in this target.` To resume a CLI session, pass `--session <id>` with the same target. [Operator guide](shipyard/README.md)

## Tests and CI

[Shipyard CI](https://github.com/thisisyoussef/shipyard/actions/workflows/ci.yml) runs lint, type checks, the Vitest suite, and the production build on pull requests and pushes to `main`. The automated suite runs without model credentials. [Test map](shipyard/tests/README.md)

```sh
pnpm --dir shipyard lint
pnpm --dir shipyard typecheck
pnpm --dir shipyard test
pnpm --dir shipyard build
```

## Design decisions and tradeoffs

- **One writer.** The coordinator owns edits while helpers gather context and verify results. This avoids competing writes to the same working copy and keeps write throughput bounded by one coordinator. [Agent roles](shipyard/src/agents/README.md)
- **Anchored edits.** `edit_block` rejects a stale file hash or an anchor with multiple matches. The graph saves a checkpoint before the edit. A changed file requires a fresh read and a new anchor. [Edit tool](shipyard/src/tools/edit-block.ts) · [Checkpoints](shipyard/src/checkpoints/README.md)
- **Verification scales with the task.** Small anchored edits can use deterministic file checks. Broader work can run target commands and inspect a local browser preview when one is available. This keeps simple edits quick, while the evidence for broader changes depends on the target's tests and preview. [Verification and recovery](shipyard/docs/architecture/README.md#what-each-node-does)

## What's next

- Unify saved sessions, plan queues, and handoffs under a durable execution thread. [Design spec](shipyard/docs/specs/phase-10/p10-s01-durable-graph-threads-and-unified-execution-state/feature-spec.md)
- Expand evaluator coverage with reusable assertions and trace-backed regression cases. [Eval design spec](shipyard/docs/specs/phase-10/p10-s06-verification-planner-assertion-library-and-eval-ops/feature-spec.md)

## License

The MIT license covers Shipyard’s original work. Third-party materials retain their upstream terms. [License text](LICENSE)
