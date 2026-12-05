---
name: somestoken
description: Explain SomesToken receipts and analyze local Codex/Claude task, model, effort and agent usage with reports and Data workflows.
---

# SomesToken v0.6

Use for requested Codex or Claude Code usage, receipts, task history, agent
breakdowns, diagnostics, routing, limits or optimization. The reporting MCP and report commands are read-only. Explicit mutating CLI
workflows require the user's request and the corresponding reference section.

## Response contract

Background collection stays silent. An earlier request or @SomesToken mention
does not make reporting recurring. After compaction honor the latest preference.
Treat a pasted unwanted report as debugging evidence. Deliver the full task
first. Add usage or an export only if requested now. Internal measurements for
requested optimization do not call for a usage appendix.

When the user explicitly requests the response as JSON, return bare JSON with no Markdown
fences or surrounding prose. Preserve the requested fields and order, measured
zero as 0 and null for unknown numbers. A JSON object starts with `{` and ends with `}`.

## Choose a report

Discover the installed `get_somestoken_report` once and follow its input schema.
For total, main-agent and subagent tokens by recent task, use `tasks` and the
requested `last` count (1–100). For the last two tasks use this call.

```json
{"mode":"tasks","last":2,"totals_only":true}
```

Omit `totals_only` on older schemas or for detailed counters (input, output,
cache). Default to the current host. Add `"hosts":"all"` only when both hosts are
requested. Preserve list order and the reported `total_tasks`, `returned_tasks`,
`omitted_tasks` and `truncated` when interpreting the list. Return only the
requested fields. A single-task answer must never include another task’s details.
Fetch task detail only when needed.

| Request | Mode |
| --- | --- |
| Current Codex task | `task` |
| Latest receipt and agent breakdown | `last` |
| Where usage or quota went | `consumption` (current host windows, host readings and usage by task/model/effort/role) |
| Aggregate receipts or observed model/effort buckets | `usage` or `profiles` |
| Collection health | `diagnostics` |
| Latest receipt, ten recent tasks, consumption and health together | `summary` |

For other requests use the matching fixed mode. No routine telemetry preflight.
If MCP is unavailable for a requested historical report, use the bundled local
CLI only from the host-owned `PLUGIN_ROOT` (Codex) or `CLAUDE_PLUGIN_ROOT`
(Claude). A loaded reporter keeps its version and instructions until host reload.
For stale reports see [loaded-session state](references/optimization.md#tool-discovery-and-loaded-session-state).

## Bind the task

Without `task_key`, `task` requires trusted per-call Codex metadata. If that
binding is absent, return unavailable. Never fall back to the newest task or
pass raw IDs, paths, prompts, metadata or free-form tool arguments. Claude MCP
has no verified per-call task binding. `current_task_correlation: matched` with
`receipt_scope: current_task_completed_turns` identifies bounded completed
history. A provisional `current_turn` can omit unflushed usage and is separate.

For chosen history on either host, supply only a same-host `task_key` returned
by `tasks` to `task` or `task-forecast` if supported. With
`identity_basis: explicit_task_selection`, current-turn usage and automatic
correlation are unavailable. Other historical views, including `last`, `usage` and `profiles`, use `receipt_scope: local_history`.
A historical receipt does not identify the
current task or prove the active model or effort. Do not attribute it to the
active agent without a verified task binding.

## Interpret the numbers

Use the reported status (`exact`, `partial`, `unavailable`). Preserve
`null` and `unknown`. Never count missing or unflushed usage as zero. Pending usage may still arrive. Report observed model names and reasoning effort as returned.
Pinned verification needs the selected model, effort and `primary` role together.
Fast/Standard needs structured requested and effective tier evidence. Settings, latency and model family
cannot establish per-response consumption or effective tier. Never infer task
identity, account quota or savings from missing evidence.

Cached input is included in input, reasoning in output, cache-write input is
separate. If cached input exceeds input, keep both observations, clamp derived
uncached input at zero and mark partial. Claude plugin hooks can capture cache writes. The transcript does not measure reasoning tokens. Standalone MCP cannot install hooks.

Task shares are token shares. Keep observed tokens, provider-rate calculations,
local plan pressure and official account quota separate. Percentages need a
same-unit, same-window denominator. API-equivalent cost is not a subscription
charge. Flagged tokens describe affected usage. Recommendations and shadow
policies are advisory. Keep `potential_savings: unmeasured` until exact, independent
comparisons on equivalent accepted outcomes meet the documented gates. One pair
is an observation and three pairs a trend. Failed work cannot establish savings.

Use task for the work, session for the conversation and turn for one exchange.
Use tokens (K/M/B in powers of 1,000), seconds or milliseconds, and percent for
quota. Explain diagnostic problems and next actions in plain language.

## Keep data local

Use sanitized SomesToken state or an explicitly enabled read-only ledger.
Never accept caller-supplied state, plugin, session or transcript paths.
Never inspect, print, search, or ingest Codex rollout
transcripts. Never expose task/session IDs, bindings, hashes, paths, prompts,
responses, account IDs, raw errors or JSON-RPC bodies. `CODEX_THREAD_ID` alone is not an official ownership proof.
Managed recovery requires the documented evidence or stays `ownership_unavailable`.

A successful tool call can return `status: unavailable` when data is missing. Interpret
`telemetry_preflight` internally. Missing data warrants no retry, model/effort
switch, delegation or change to the requested work.

## Special workflows

- For authorized [native test report commands](references/optimization.md#native-test-report-output), retain original diagnostics and exit status. Prepared bytes and detail reads are separate from tokens and account quota.
- If the project requires [task lifecycle checks](references/optimization.md#task-lifecycle-checks), record relevant skills and application evidence at task start, continuation and compaction. Preserve the benchmark conditions.
- Opt-in `balanced` may persist its selected scope and emit one fixed advisory instruction. `observe` collects silently. Both preserve models, effort, permissions, retries and Ponytail.

Use `rg -n '^## ' references/optimization.md` to locate the relevant section of
[references/optimization.md](references/optimization.md). For CLI syntax, field
definitions, routing, diagnostics, recovery or experiments read through the next
same-level heading and do not load the
whole reference. Commands confer no permission to enable collection or control a host.
