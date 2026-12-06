---
name: somestoken
description: Explain SomesToken receipts and analyze local Codex/Claude task, model, effort and agent usage with reports and Data workflows.
---

# SomesToken v0.6

The reporting MCP and report commands are read-only. Explicit mutating CLI
workflows require the user's request and the corresponding reference section.

## Response contract

Background collection stays silent. An earlier request or @SomesToken mention
does not make reporting recurring. Honor the latest preference after compaction.
A pasted unwanted report is debugging evidence. Deliver the task first. Include
usage or an export only when requested now.

When the user explicitly requests JSON, return bare JSON with no Markdown fences or prose.
Preserve the requested fields and order, measured zero and null for unknowns.

## Choose a report

Use the loaded `get_somestoken_report` schema. Discover it once if needed.
For total, main and subagent tokens by recent task, use the advertised rows format.

```json
{"mode":"tasks","last":2,"format":"rows"}
```

Set `last` to the requested count (1–100). Read `report.answer.rows` newest first
with coverage, report status and freshness. `report.answer.other_tasks` counts
remaining tasks in scope. Default to this host. Add `"hosts":"all"` only when both
hosts are requested. For task keys or a schema without rows, use `totals_only:true`
if advertised. Otherwise read `report.tasks` from plain `tasks`. Use plain `tasks`
for input, output, cache or model detail. Return only the requested tasks and fields.

Use `last` for the latest receipt and its agents, `consumption` for quota windows,
`usage` or `profiles` for groups, and `diagnostics` for collection health.
Skip routine preflight. If historical MCP reporting is unavailable, the bundled CLI
must come from host-owned `PLUGIN_ROOT` (Codex) or `CLAUDE_PLUGIN_ROOT` (Claude).

## Bind the task

Without a key, `task` needs trusted per-call Codex metadata. If absent, report
unavailable. Never select the newest task as a substitute. Claude MCP lacks this
binding. For selected history, pass only a same-host `task_key` returned by
`tasks` to an advertised `task` or `task-forecast`. With `identity_basis: explicit_task_selection`, both current-task correlation
and current-turn usage are unavailable. Only `current_task_correlation: matched`
with `receipt_scope: current_task_completed_turns` identifies completed turns
of the current task. Provisional current-turn usage may omit unflushed counts. With `receipt_scope: local_history`,
a historical receipt does not identify the
current task or prove the active model or effort. Do not attribute it to the
active agent without a verified task binding.

## Interpret and protect the data

Use the reported status (exact, partial or unavailable). Preserve
`null` and `unknown`. Missing or unflushed counts stay unknown. Report observed model names and reasoning effort as returned.
Pinned verification needs the selected model, effort and primary role. Effective
tier needs structured requested and effective values. Cached input is included
in input, reasoning in output, cache writes separate. Claude transcripts do not
measure reasoning. Keep token shares, rate estimates and official quota separate.
Keep `potential_savings: unmeasured` until independent, exact comparisons on
equivalent accepted work meet the [comparison criteria](references/optimization.md#efficiency-work-and-experiments).

Use sanitized local state or an explicitly enabled read-only ledger. Reject
caller-supplied paths, prompts, raw IDs and metadata. Never inspect, print, search, or ingest Codex rollout
transcripts. Never expose identifiers, bindings, hashes, paths, prompts, responses,
raw errors or RPC bodies. `CODEX_THREAD_ID` alone is not an official ownership proof.
Without documented recovery evidence, keep `ownership_unavailable`. Missing data
does not authorize retries, model or effort changes, or delegation.

## Specialized workflows

For a requested forecast, quota analysis, recovery, routing or experiment, locate
its heading in [references/optimization.md](references/optimization.md).
See [telemetry preflight](references/optimization.md#telemetry-preflight) for CLI
fallback and [loaded-session state](references/optimization.md#tool-discovery-and-loaded-session-state) for schema changes.
For [test output](references/optimization.md#native-test-report-output) preserve
diagnostics and exit status. When a project requires [task lifecycle checks](references/optimization.md#task-lifecycle-checks),
record skills and evidence at start, continuation and compaction. Preserve benchmark
conditions. For opt-in policy controls use [active efficiency policy](references/optimization.md#active-efficiency-policy). Read only the needed section and do not load the
whole reference.
