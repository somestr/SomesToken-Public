# SomesToken

<img src="plugins/somestoken/assets/somestoken-icon.png" alt="SomesToken ST icon" width="128" height="128">

**Free, local token-usage reports for Codex and Claude Code.** Created and maintained by [Somestr](https://github.com/somestr). MIT licensed, with no paid tier.

SomesToken records the token usage that Codex and Claude Code already expose. It reports that usage by task, model, reasoning effort, main agent and subagents, cache use and account quota observations. Everything runs on your machine, and reports appear only when you ask for them.

SomesToken measures usage. It does not claim to save tokens, quota or money. Savings are not measured, and in our trials so far its optional efficiency guidance has not measurably reduced cost. If verified savings are ever established, this README will state them together with the evidence.

## What you can rely on

- **Usage by task.** Once you opt in (see [Install](#install)), each task's usage is split by model, reasoning effort, main agent and subagents, cache reads and writes, with account quota windows shown separately. Quota is shared by the whole account, so tasks get token shares, never quota shares.
- **Honest labels.** Every figure is `exact`, `partial`, `pending` or `unavailable`. Missing data never becomes zero. Prices are calculated from published rates and are not bills.
- **Local and private.** Hooks and reports make no model calls, send no telemetry and upload nothing, and there is no web dashboard. See [Privacy](#privacy) for the two places where more than numbers is kept locally.
- **Read-only reporting.** Reports never change a model, reasoning effort, plan, permission or task. The one part that edits files is the `somestoken-code` skill described below, and only for code changes you ask for.
- **Bounded.** The workspace store and Claude's numeric feed are capped at 64 MiB each. Hooks do bounded work: a Claude hook parses at most 64 MiB of new transcript and leaves larger catch-up work to the background collector. Past 64 MiB, a Claude turn receipt is read from a checkpoint that an earlier turn stored. When no usable checkpoint exists, for example in a session that was already that large when you updated, one turn is `unavailable` while the counter is rebased; with the Claude opt-in, the collector still records its usage.

These points are covered by a private automated test suite that uses synthetic data and by daily use on the maintainer's Mac (macOS, Apple silicon). Other machines have not been verified.

## What the plugin adds

- **Hooks** in Codex and Claude Code that record each turn's usage as it completes.
- **A read-only reporting tool** (MCP) and the `somestoken` skill, which answers usage questions.
- **`somestoken-quota-handoff`**, off by default: quota notices and, if you choose, a progress note before a limit.
- **`somestoken-code`**: your agent may use this skill for code review and refactoring requests in Swift, Python, Go, Java, JavaScript or TypeScript. A review only reports findings. For a change, the skill wraps the edit in two commands that run your project's tests. The edit stays only when the tests pass; otherwise the skill restores the files it was asked to change. Its working state lives under `.git/somestoken-change/`.

## What it does not promise

- **Savings.** Fewer tokens, less quota or lower cost are not claimed.
- **Bills.** Calculated prices are estimates from published rates, not invoices.
- **Forecast accuracy.** Forecasts are experimental until enough of your own completed tasks calibrate them.
- **Other platforms.** Only macOS on Apple silicon is validated. Linux and Windows are not verified.
- **Other hosts.** Only Codex (Desktop and CLI) and Claude Code are supported.
- **Unlimited history.** At most 100,000 responses or 90 days are kept, and the 64 MiB store can evict older responses sooner (about three weeks on the maintainer's Mac); the oldest go first.
- **Usage that never reaches the transcript.** Model calls that a Claude Code mod makes in the background, such as keep-warm pings from the cache-tax mod, are not written to the transcript, so SomesToken does not count them.
- **Codex auto-review without the Codex opt-in.** Codex runs an auto-review in a thread of its own. With Codex history collection on, a Codex turn receipt adds the usage of the turn's auto-reviews; without it, the receipt leaves them out, even when it reads `exact`. A review saved without per-response usage makes the receipt `partial`. Codex does not name the review model, so review tokens are not priced and the receipt's credits are a lower bound.
- **Spawned Codex agents without the Codex opt-in, or still working.** Codex runs each spawned agent in a thread of its own. With Codex history collection on, a Codex turn receipt adds the usage of the spawned agents that worked for the turn once they have finished. An agent still working when the turn ends, or one that cannot be read, makes the receipt `partial`; an agent rollout over 64 MiB, for example from large tool output, is not read. Without the opt-in, the receipt of a turn during which an agent started reads `partial` and leaves the agent's tokens out. Agent tokens are not priced, because an agent can run another model, so the receipt's credits are a lower bound.
- **A Claude answer written late.** Claude Code can run its Stop hooks before it writes the turn's last response. SomesToken waits up to 2 seconds for it. If the answer arrives after that wait, the receipt can read `partial`. When the delay is the only issue, the next turn's receipt can include that usage.
- **Overlapping Claude turn usage.** If a Stop reads usage already set aside for another turn's final response and the turn IDs conflict, the competing receipt can read `unavailable`. A continued turn keeps its previously measured usage as `partial`. The matching turn can recover its usage once. Additional transcript growth observed during the conflict can stay out of later receipts.
- **Busy receipt state.** A Stop hook waits up to 2 seconds for another writer to release the receipt-state lock. If it stays busy, the turn can have no receipt and a later receipt can include its usage.
- **Conversations without per-response usage.** Some Codex Desktop threads (seen with 0.166) store a conversation without per-response usage. SomesToken does not count them and names the gap `legacy_context_unavailable`.
- **Archived Codex sessions.** The collector reads `~/.codex/sessions` only. Archiving a session in Codex moves its file to `~/.codex/archived_sessions`: usage already collected stays in your history, usage the collector had not read yet is not counted, and sessions archived before you opted in are never read.
- **Codex hook approval after a SomesToken update.** Updating SomesToken changes the plugin fingerprint. Codex Desktop can show **Hook failed** while the new hooks are marked `modified`. Run `npm run setup -- --verify` to check the installed version and its 11 hooks. If it asks for a review, run `codex` in a terminal and open `/hooks`. [Codex Desktop tracking issue](https://github.com/openai/codex/issues/37362)

## Requirements

- macOS (validated on Apple silicon).
- Node.js 24 or newer.
- Codex Desktop or CLI, Claude Code, or both.
- No `npm install`: the runtime has no dependencies.

## Install

```sh
git clone https://github.com/somestr/SomesToken-Public.git SomesToken
cd SomesToken
npm run build
```

Keep the folder on your startup disk, outside Desktop, Documents and Downloads (your home folder works): the background collector runs from it, and macOS can deny background jobs access to those places.

**Codex:**

```sh
npm run setup -- --check
```

If setup reports `install_required` or `update_required`, run `npm run setup -- --apply`. For `enable_required`, enable the plugin in Codex. Then verify approval for this checkout.

```sh
npm run setup -- --verify
```

`ready` confirms the installed version and all 11 hooks are trusted and enabled. If Codex reports outstanding hooks or cannot read their status, run `codex` in a terminal and open `/hooks` to review them.

**Claude Code:**

```sh
claude plugin marketplace add ./
claude plugin install somestoken@somestoken-local --scope user
```

**Task history (macOS, both hosts):** task lists, daily totals and quota windows come from a background collector that runs every 30 seconds. It reads your session history only after you opt in for each host you use. Then install it once:

```sh
node plugins/somestoken/bin/report.mjs --enable-codex-ledger="$HOME/.codex/sessions"   # Codex
node plugins/somestoken/bin/report.mjs --enable-claude-feed                          # Claude Code
npm run setup -- --collector
```

Without these steps, the hooks still record each turn's usage. The [setup guide](docs/setup.md) covers the collector, verification, updates and removal.

## Use

In Codex, mention `@SomesToken`, for example: `@SomesToken what did this task use?` In Claude Code, ask for a SomesToken report; the plugin's skill answers through its read-only reporting tool.

From a terminal in the SomesToken folder:

```sh
node plugins/somestoken/bin/report.mjs --diagnostics --json
node plugins/somestoken/bin/report.mjs --summary
node plugins/somestoken/bin/console.mjs --view=tasks
node plugins/somestoken/bin/console.mjs --view=tasks --last=2 --totals-only --json
```

For recent task totals, the reporting tool accepts `mode: "tasks"`, `last: 2` and `totals_only: true`. Each row shows recorded total, main-agent and subagent tokens with its coverage. A zero is measured and `null` means the count is unknown. Use the row’s `task_key` in the same host’s `task` report for model and source details.

For just the counts and coverage, request `format: "rows"` in `tasks` mode. The `report.answer` object contains the newest rows in order and `other_tasks`, the number of additional retained tasks in the requested host scope. An unavailable count is `null`. The enclosing report gives the snapshot’s freshness and scope.

## Privacy

Hooks and reports make no model calls, send no telemetry and upload nothing. The collector asks the locally installed Codex app-server for account quota, and Codex may contact OpenAI to answer. SomesToken does not call a billing API or scrape a dashboard.

With your opt-in, the collector reads Codex's saved sessions and Claude Code's transcripts (`~/.claude/projects`) to extract usage numbers; it does not copy them. With the Codex opt-in, the Codex Stop hook also reads the auto-review and spawned-agent sessions that Codex saved during the turn, for the same numbers. Stored reports keep counters, timestamps, model names, fixed reason codes and hashed identities. They exclude prompts, responses, reasoning, source code, diffs, tool output, secrets, raw transcripts, working directories, absolute paths and account identifiers.

Two places keep more, and both stay on your machine:

- The collector's private source registry keeps the local paths of sessions it is allowed to read, so it can refresh them.
- Quota-handoff notes are off by default. When you turn them on, they can contain task context and local paths.

Neither appears in reports or is uploaded.

## Overhead

When nothing has changed, a collector run checks file metadata, refreshes quota and exits. On the maintainer's Mac, with history at the storage limit, a Claude hook usually takes 0.1–0.3 s and a collector pass about 10 s while sessions are active. That is one machine, not a benchmark.

## Status

Public beta. SomesToken is developed and tested in a private repository, and this repository receives tested releases. Report bugs in [Issues](https://github.com/somestr/SomesToken-Public/issues) using synthetic reproductions; never attach transcripts, usage logs or source registries. For vulnerabilities, follow the [security policy](SECURITY.md).

## License

[MIT](LICENSE). Keep the copyright notice when you redistribute SomesToken.
