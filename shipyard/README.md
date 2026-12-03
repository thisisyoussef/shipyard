# Shipyard

Shipyard is a TypeScript coding agent for repository work that needs to survive
an interrupted run. The terminal and browser workbench share a runtime that
saves sessions, edit checkpoints, and handoffs under the target's `.shipyard/`
directory.

The hosted app is down. See the [recorded rebuild log](docs/submissions/ship-rebuild/ship-rebuild-log.md#intervention-log) or start a local workbench below. The [project README](../README.md) has the architecture diagram, eval results, and CI badge.

The runtime handles three types of turn.

- target-manager turns when Shipyard is started without `--target`
- planning turns for `plan:`, followed by `next` and `continue`
- standard code turns through the graph runtime with raw fallback parity

## Docs Map

- [`docs/README.md`](./docs/README.md): durable docs hub
- [`docs/demo/mvp-demo-script.md`](./docs/demo/mvp-demo-script.md): short demo
  walkthrough for target-manager, chat, and file/output evidence flow
- [`docs/demo/final-demo-script-ship-clone.md`](./docs/demo/final-demo-script-ship-clone.md):
  first-take final demo walkthrough for the local Ship-clone rebuild target,
  including the surgical-edit, diff, and trace flow
- [`docs/architecture/README.md`](./docs/architecture/README.md): runtime,
  graph, and session-artifact diagrams
- [`docs/architecture/hosted-railway.md`](./docs/architecture/hosted-railway.md):
  hosted Railway contract and deploy flow
- [`docs/ops/remote-linux-mission.md`](./docs/ops/remote-linux-mission.md):
  Linux VM deployment pack for long-running missions, remote workbench access,
  and scheduled Vercel publishing
- [`src/README.md`](./src/README.md): source tree guide
- [`src/plans/README.md`](./src/plans/README.md): persisted planning/task-runner
  guide
- [`ui/README.md`](./ui/README.md): React frontend guide
- [`tests/README.md`](./tests/README.md): test suite map
- [`CODEAGENT.md`](./CODEAGENT.md): implementation contract and runtime notes
- [`PRESEARCH.md`](./PRESEARCH.md): concise architecture recommendation

## Current Capabilities

- persistent per-target sessions stored under `target/.shipyard/`
- target-manager mode that can list, select, create, and enrich targets before
  code execution starts
- persisted plan queues stored under `target/.shipyard/plans/` with `plan:`,
  `next`, and `continue`
- shared turn execution used by terminal and browser mode for both code and
  target-manager phases
- graph runtime with explicit `triage -> plan -> act -> verify -> recover -> respond`
  routing, a bounded direct-edit fast path for tiny UI/copy edits, and raw
  fallback parity
- coordinator heuristics that can escalate to explorer, planner, verifier, and
  browser-evaluator helpers when the request needs them
- browser file attachments stored under
  `target/.shipyard/uploads/<sessionId>/` and injected back as bounded receipts
- shared scaffold presets for new targets plus one-shot bootstrap of an
  already-selected empty target
- first-class `load_spec`, `bootstrap_target`, and `deploy_target` tool support
  in the code phase
- browser workbench file diff previews, command output history, saved-run
  resume, target switching, enrichment status, and deploy status in one shell
- active-turn interruption via `Ctrl+C` in the terminal REPL and `Cancel turn`
  in the browser workbench
- checkpoint-backed recovery for surgical edits
- local JSONL tracing with optional LangSmith trace export
- per-turn execution fingerprints surfaced in terminal output, browser
  completion state, and trace metadata so local vs hosted/runtime routing is
  visible without digging through code
- long-run `ExecutionHandoff` artifacts for reset-aware resume flows
- deterministic verification for direct-edit happy paths, with explicit fallback
  to the heavier verifier lane when bounded evidence is not enough

## Quick Start

Use Node.js 20.20.2 and pnpm 10.33.0 to match CI. Install Git and ripgrep (`rg`), then run the setup from the repository root.

```sh
pnpm --dir shipyard install --frozen-lockfile
pnpm --dir shipyard test-target:init
pnpm --dir shipyard build
```

Copy [the environment template](.env.example) to `.env` in this directory and
set a model provider key for live turns. Choose either command to open the
sample target.

```sh
pnpm --dir shipyard test-target:cli
pnpm --dir shipyard test-target:ui
```

Run the first command from the repository root to open target-manager mode.
Run the second to resume a saved session against the sample target.

```sh
node --env-file-if-exists=shipyard/.env shipyard/dist/bin/shipyard.js --targets-dir ./test-targets
node --env-file-if-exists=shipyard/.env shipyard/dist/bin/shipyard.js --target ./test-targets/tic-tac-toe --session YOUR_SESSION_ID
```

## Model Provider Defaults

Shipyard now defaults to Anthropic. Set `ANTHROPIC_API_KEY` before running
live turns. The shipped Anthropic model default is `claude-opus-4-6`.

If you want to route turns through OpenAI instead, set
`SHIPYARD_MODEL_PROVIDER=openai` and provide `OPENAI_API_KEY`.

Optional Anthropic tuning env vars:

- `SHIPYARD_ANTHROPIC_TIMEOUT_MS`
- `SHIPYARD_ANTHROPIC_MAX_RETRIES`
- `SHIPYARD_ANTHROPIC_MODEL`
- `SHIPYARD_ANTHROPIC_MAX_TOKENS`

Optional OpenAI tuning env vars:

- `SHIPYARD_OPENAI_TIMEOUT_MS`
- `SHIPYARD_OPENAI_MAX_RETRIES`
- `SHIPYARD_OPENAI_MODEL`
- `SHIPYARD_OPENAI_MAX_TOKENS`

For one-shot external spec-pack runs, use:

```bash
pnpm --dir shipyard manual:spec-pack -- --spec-root /abs/path/to/spec-pack --instruction-file /abs/path/to/prompt.md
```

The runner mounts the pack at `.shipyard/spec` inside a disposable target so
the model can read it with target-relative tool paths without tripping the
bootstrap empty-target guard.

## Operator Controls

- In terminal mode, `help` shows built-in commands including `target`,
  `plan:`, `next`, `continue`, and `ultimate ...`.
- In terminal mode, press `Ctrl+C` while a turn is running to cancel the active
  turn or an active `ultimate` loop without closing Shipyard.
- In browser mode, use the composer's `Cancel turn` control to interrupt the
  active run. The composer keeps your draft so you can send the next
  instruction as soon as the session returns to ready.
- In browser mode, `ultimate start <brief>` launches the always-on handoff loop
  and any follow-up human message while that run is active is queued as
  feedback for the next simulator cycle. The header badge can now pause the
  loop for quick manual edits, return the composer to normal instructions while
  preserving the standing brief, and resume or clear that paused loop later.
  Use `ultimate stop` or the normal cancel control to interrupt it completely.
- In browser mode, `/human-feedback` serves a stripped-down operator page that
  sends notes through the same websocket instruction path so you can feed the
  running ultimate loop without opening the full workbench shell.

## Long-Run Mission Control

- `pnpm mission:watchdog -- --config /abs/path/to/mission.config.json` launches
  a two-layer supervisor for long-running `ultimate` sessions.
- `pnpm mission:launch-agent -- --config /abs/path/to/mission.config.json`
  writes a locked bootstrap env file, installs a per-mission macOS LaunchAgent,
  and keeps the watchdog restartable even after the launching terminal or app
  goes away.
- The inner mission controller (`scripts/ultimate-mission-control.ts`) keeps a
  passive websocket attached so local preview supervision stays alive, polls
  authenticated `/api/health` runtime telemetry, captures session + handoff
  backups, restarts the UI runtime on crashes/stalls/memory pressure, and
  replays the saved `ultimate start` brief plus sticky human feedback after
  recovery. Before each fresh runtime launch it also repairs the saved session
  JSON and active handoff from the latest mission backups when those artifacts
  are missing or corrupt.
- The outer watchdog (`scripts/ultimate-mission-watchdog.ts`) supervises the
  controller itself by watching the heartbeat in `mission-state.json` and
  respawning mission control if the inner loop exits or stops updating.
- Mission bundles live outside source control alongside the target (for
  example `target/.shipyard/ops/<sessionId>/`) and typically contain
  `mission.config.json`, a durable `brief.md`, and a `sticky-feedback.json`
  array. Long-run bundles can also declare `environment.envFiles` so cold-start
  relaunches have a durable secret source instead of depending on the shell
  environment that originally launched Shipyard.
- See [`docs/architecture/mission-control.md`](./docs/architecture/mission-control.md)
  for the config contract, state files, and failure-recovery flow.

## Repo Map

```text
shipyard/
  docs/          durable docs, architecture notes, and spec packs
  src/           CLI, runtime, tools, plans, preview, hosting, and UI backend
  tests/         Vitest suites and manual smoke scripts
  ui/            React + Vite browser workbench
../test-targets/
  tic-tac-toe/   checked-in greenfield test target scaffold for local Shipyard runs
```

## Request Lifecycle

1. `src/bin/shipyard.ts` resolves either a concrete target or a targets
   directory, restores or creates a session, and chooses terminal or browser
   mode.
2. `src/engine/loop.ts` and `src/ui/server.ts` route `plan:` to
   `src/plans/turn.ts`, route `next` / `continue` to
   `src/plans/task-runner.ts`, route `ultimate ...` to
   `src/engine/ultimate-mode.ts`, and send standard instructions to
   `src/engine/turn.ts`.
3. `src/context/discovery.ts`, `src/context/envelope.ts`, and
   `src/engine/runtime-context.ts` build the stable, task, runtime, and session
   context for the selected phase.
4. `src/engine/graph.ts` first classifies the request in `triage`, then decides
   whether to stay lightweight or go planner-backed in `plan`, executes the
   raw tool loop in `act`, verifies with command checks and optional browser
   evaluation in `verify`, and restores checkpoints in `recover`.
5. `src/tools/*` and `src/tools/target-manager/*` interact with the target
   repository, target catalog, spec files, bootstrap presets, and deploy
   provider.
6. `src/tracing/*` and `target/.shipyard/` capture sessions, plans, uploads,
   checkpoints, artifacts, browser-evaluator captures, and traces.

For day-to-day local verification, the recommended target is
`../test-targets/tic-tac-toe` rather than pointing Shipyard at its own source
tree.

## UI Runtime

The current browser workbench uses:

- Node's built-in `http` server plus `ws` for the local backend transport
- a single React SPA built with Vite into `shipyard/dist/ui`
- the same persisted Shipyard session and engine state used by terminal mode
- a typed event bridge that streams session state, tool activity, file events,
  turn summaries, preview state, target-manager state, deploy state, uploads,
  and trace metadata over one WebSocket connection
- browser-visible context receipts and reload-safe session rehydration for the
  active session
- a dedicated `/api/uploads` intake that stores supported text attachments under
  `.shipyard/uploads/<sessionId>/` and clears pending receipts after the next
  turn handoff
- a split-pane shell: transcript and composer on the left, file diff plus
  command output on the right, and a drawer for session details, run history,
  and injected context
- a target header that surfaces enrichment state, deploy readiness, publish
  errors, and the latest production URL when one exists
- an optional hosted access gate when `SHIPYARD_ACCESS_TOKEN` is configured

The backend half of this mode lives in `src/ui/`. The frontend shell lives in
`ui/`. Both are documented in the local README files for those directories.

Shipyard prints both the active workspace path and target path when `--ui`
starts. If the requested UI port is already occupied by another local Shipyard
runtime, it will move to the next open port and report which session already
held the original port.

## Hosted Railway Baseline

The current hosted Railway path keeps the existing browser runtime and
target-manager flow:

- if Railway is connected to the full repo, set the service `Root Directory`
  to `/shipyard`
- point Railway config-as-code at `/shipyard/railway.json`
- let Railway build from the checked-in `/shipyard/Dockerfile`, which installs
  dependencies, compiles `dist/`, prunes to production dependencies, and keeps
  the final image limited to runtime assets
- run Shipyard in browser mode from that same app root with the compiled
  entrypoint: `node --env-file-if-exists=.env ./dist/bin/shipyard.js --ui`
- keep `playwright` and `@playwright/browser-chromium` in dev-only install
  scope so the hosted production image can drop them during `pnpm prune --prod`;
  browser evaluation now lazy-loads that runtime and degrades cleanly when it
  is absent
- set `SHIPYARD_TARGETS_DIR=/app/workspace`
- prefer `SHIPYARD_UI_HOST=0.0.0.0`; when Railway-hosted env signals are
  present, Shipyard now also falls back to `0.0.0.0` automatically if that
  override is missing
- let Railway provide `PORT`; Shipyard falls back to it when
  `SHIPYARD_UI_PORT` is unset
- attach a persistent volume at `/app/workspace` and enable
  `SHIPYARD_REQUIRE_PERSISTENT_WORKSPACE=1` once the mount exists
- set `SHIPYARD_ACCESS_TOKEN` if the public workbench should require a shared
  access token
- set `OPENAI_API_KEY`, `SHIPYARD_MODEL_PROVIDER=openai`, and
  `SHIPYARD_OPENAI_MODEL=gpt-5.4` to pin hosted Railway production to
  OpenAI even though local Shipyard defaults remain Anthropic
- keep the current hosted token in the ignored `shipyard/.env` file for local
  operator convenience; `node scripts/print-hosted-access-url.mjs` prints a
  bootstrap link from that file
- prefer hosted-safe GitHub auth in Railway by setting one of:
  `GITHUB_TOKEN`, `GITHUB_OAUTH_TOKEN`, or the GitHub App tuple
  `GITHUB_APP_ID` / `GITHUB_APP_INSTALLATION_ID` /
  `GITHUB_APP_PRIVATE_KEY`; local `gh` CLI auth is not treated as the hosted
  source-of-truth path
- set `VERCEL_TOKEN` to enable `deploy_target` and automatic public publishing
  after successful edited turns, including successful edited `ultimate`
  cycles; Shipyard now creates or recovers a
  deterministic `.vercel/project.json` link for each target on first deploy
  and disables Vercel Authentication by default so the resulting production
  URL stays shareable
- set `SHIPYARD_VERCEL_PUBLIC_DEPLOYS=0` only when you intentionally want to
  preserve an existing protected Vercel project instead of Shipyard's
  public-by-default deploy behavior
- use `/api/health` for the service health check
- hosted runtime metadata persists under `.shipyard/hosting/runtime.json`
  inside the persistent workspace so Railway restarts can restore hosted mode,
  workspace binding, degraded-source state, and the last resumed session id
- keep the three hosted surfaces distinct:
  - the Shipyard service URL is the Railway-hosted operator runtime
  - the private preview URL is the internal target-app preview, when present
  - the public deployment URL is the external app URL produced by deploy flows

The [GitHub Actions deploy workflow](../.github/workflows/railway-main-deploy.yml)
builds and pushes a container image from `shipyard/` and deploys it to Railway.

Hosted Shipyard keeps preview supervision for capability checks and browser
evaluation, but the operator surface emphasizes target selection, file/output
evidence, and the deployed app URL rather than a loopback preview tab.

See [`docs/architecture/hosted-railway.md`](./docs/architecture/hosted-railway.md)
for the hosted start contract, persistence behavior, and operator flow.
