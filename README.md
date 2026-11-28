# Research Lackey

Scheduled research Runs on Cloudflare Workers. A Worker serves a React homepage and a read-only JSON API backed by D1.

## Setup

1. Install Node (version in `.nvmrc`), then `npm ci`.
2. `npx wrangler login` once, for remote D1 commands and manual deploys. Merging to `main` deploys through CI.
3. Create `.dev.vars` (gitignored) for local settings and secrets:

   ```
   LOG_LEVEL=debug
   APP_ENV=dev
   CF_ACCOUNT_ID=<Cloudflare account ID>
   AI_GATEWAY_ID=<AI Gateway ID>
   CF_AIG_TOKEN=<AI Gateway token>
   AI_GATEWAY_BYOK_ALIAS=<alias of the stored Anthropic key; omit if it is "default">
   ```

   Runs call Claude through AI Gateway, which stores the Anthropic key. `APP_ENV=dev` tags local calls `env=dev` in the gateway logs; production is `prod`. A Run whose new Items reach Synthesis makes one real, billed model call.

4. `npm run dev`, then open `http://localhost:8787`.

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Build the SPA, apply local D1 migrations, serve on `:8787` |
| `npm test` | Lint, format check, type checks, unit tests (no Workers runtime, no network) |
| `npm run test:integration` | The Worker end to end in the Workers runtime with local D1 |
| `npm run check` | Both suites |
| `npm run docs:interfaces` | Regenerate `docs/interfaces.md` from `src/core/ports.ts`. A unit test fails when it is stale |
| `npm run types` | Regenerate `worker-configuration.d.ts` after changing `wrangler.jsonc` |
| `npm run run:local -- --topic <id>` | Start a manual Run against `npm run dev` and print its Run ID (`--port` if not 8787) |
| `npm run replay -- --run <id> --from triage\|synthesis --config <file>` | Replay a local Run from a stage with another config and print the Replay's Run ID (see [Replay](#replay)) |
| `npm run replay -- --from-prod <id> --from triage\|synthesis --config <file>` | Copy a production Run into local storage, then replay it locally (see [Replay a production Run](#replay-a-production-run)) |
| `npm run review-stub -- <report_id>` | Print a Markdown block for recording a verdict on a public Report and a label on each Finding (`--base-url` for a Worker other than production) |
| `npm run sources` | Print one row per Source from its Polls: last outcome, last Poll time, new Items and failures in its last 10 Runs, with Sources whose last 3 Polls all failed flagged as regularly failing. Reads production D1 through Wrangler; `-- --local` reads local D1 |
| `npm run screenshot -- <url> <out.png>` | Screenshot a page with Playwright (`--wait <selector>`, `--map <host>=<ip>`) |
| `npm run deploy` | Build and deploy to production by hand (CI does this on every merge to `main`) |

## Prompts

Each model task takes its system prompt from one file:

| File | Task |
|---|---|
| `prompts/triage.md` | Triage: scores each new Item against the Topic's research goal |
| `prompts/synthesis.md` | Synthesis: writes the Report from the highest-scoring Items |

The files are bundled into the Worker as text, so an edit takes effect when the Worker is built again:

- Local: restart `npm run dev`. A running `npm run dev` also rebuilds when a prompt file is saved and prints `Reloading local server...`; restart it when that line does not appear.
- Production: the next deploy, which CI runs on every merge to `main`.

Each Run records what it ran with when it starts. `runs.prompt_hashes` is a JSON object with one SHA-256 per prompt file, keyed `synthesis` and `triage`. `runs.config_hash` is the SHA-256 of the Run's config (`src/core/config.ts`), which is stored in `runs.config_snapshot`. A prompt edit changes that prompt's hash and nothing else; a config change, such as another model, changes only `config_hash`. To see them for a Run (`--remote` instead of `--local` for production):

```
npx wrangler d1 execute research-lackey --local --command "select id, config_hash, prompt_hashes from runs where id = '<run id>'"
```

To compare two versions of a prompt on the same Items, use a [Replay](#replay):

1. `npm run run:local -- --topic ai-infra` and note the Run ID. This Run uses the current prompts.
2. Edit the prompt and restart `npm run dev`.
3. `npm run replay -- --run <id> --from synthesis --config src/core/config.ts` (`--from triage` for a Triage prompt). The config is unchanged, so only the prompt differs.

The two Runs' `prompt_hashes` show which version each used. Each stage's output is in R2: `npx wrangler r2 object get research-lackey/runs/<run id>/steps/synthesis.json --local --pipe`.

## Replay

A Replay reruns a local Run from `triage` or `synthesis` with an alternate config, reusing the source Run's Step artifacts for the stages before it. Use it to compare models, limits or prompts without refetching.

1. `npm run dev`, then `npm run run:local -- --topic ai-infra` and note the Run ID.
2. Copy `src/core/config.ts` (or write the config as `.json`) and change it, for example `tasks.synthesis.model`. Every task's model needs an entry in `prices`.
3. `npm run replay -- --run <id> --from synthesis --config <copy>` prints `Replay <replay id>`.

A Replay is a Run of kind `replay` with `source_run_id`, `from_stage` and its config snapshot in `runs`. Its Report is not public (absent from `GET /api/reports`, 404 from `GET /api/reports/:id`), it records no Items, and it does not change a Topic's last-checked line. Its model calls are tagged `env=dev`. Prompt changes take effect after restarting `npm run dev`. Replays are local only.

### Replay a production Run

Prompts are bundled into the Worker, so a prompt edit can only be tried locally. `--from-prod` brings a production Run's input to the local Worker:

1. Edit a prompt under `prompts/` or copy and change `src/core/config.ts`, then start `npm run dev`. Log in to Cloudflare first (`npx wrangler login`).
2. `npm run replay -- --from-prod <run id> --from synthesis --config <copy>` copies the Run, then prints `Replay <replay id>`.
3. Compare the Runs: `npx wrangler d1 execute research-lackey --local --command "select id, prompt_hashes from runs"`.

The copy holds what the Replay reads: the Run row, its Topic and Sources when local D1 lacks them, the Step artifacts of every stage before `--from`, the Items those artifacts list and the Items' content. Rows are upserted and objects overwritten, so the same Run can be copied again and again. A local Run with the same ID is replaced, and the copied Items count as seen locally when the Run that first recorded them completed.

Production is only read: one `SELECT` or one object download per command, checked before each command runs. Every Wrangler command is printed with a `[prod]` or `[local]` tag. The source Run must have ended and must not be a Replay.

## Log levels

The Worker writes one JSON line per log call, with `level`, `msg` and fields. `LOG_LEVEL` sets the minimum level: `debug`, `info`, `warn` or `error`. Unknown values mean `info`.

- Production uses `info`, set in `wrangler.jsonc`. Request lines are not logged at `info`.
- Locally, `LOG_LEVEL=debug` in `.dev.vars` logs one `request` line per API call with method, path, status and duration.
- At `debug`, model calls also log the prompt and response, truncated. Token counts and the gateway log ID are logged at `info`.
- Production logs: `npx wrangler tail --format json`.

## Database

D1 schema and seed data are SQL files in `migrations/`, applied in order.

- Local: `npx wrangler d1 migrations apply research-lackey --local` (`npm run dev` does this).
- Production: `npx wrangler d1 migrations apply research-lackey --remote`.

Agents: see `AGENTS.md` and `docs/dev-loop.md`.
