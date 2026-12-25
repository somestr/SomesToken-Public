---
name: somestoken
description: Explain SomesToken receipts and analyze local Codex/Claude task, model, effort and agent usage with reports and Data workflows.
---

# SomesToken v0.6

The reporting MCP and report commands are read-only. Explicit mutating CLI
workflows require the user's request and matching reference section.

## Response contract

Background collection stays silent. An earlier request or @SomesToken mention
does not make reporting recurring. Honor the latest preference after compaction.
Pasted unwanted reports are debug evidence. Deliver first. Report or export
only if asked now.

If explicitly asked for JSON, return bare JSON without fences or prose.
Preserve requested fields, order, measured zero and null for unknowns.

## Recent tasks

Check the loaded `get_somestoken_report` schema once if needed. Use advertised rows
for total, main and subagent tokens.

```json
{"mode":"tasks","last":2,"format":"rows"}
```

Set `last` (1–100) as requested. Default to this host. Use `"hosts":"all"` only on request for both.
Read `report.answer.rows` newest first with coverage, status and freshness.
`report.answer.other_tasks` counts omissions. Give only requested rows and fields.

For keys or schemas without rows, use `totals_only:true` if advertised.
Otherwise read `report.tasks` from plain `tasks`, also for input, output,
cache or model detail.

Use `last` for the latest receipt and agents, `consumption` for quota windows,
`usage` or `profiles` for groups, `diagnostics` for collection.

## Identity

Keyless `task` requires trusted per-call Codex metadata. Otherwise (including
Claude MCP) report unavailable. Never substitute the newest task.
Use same-host `task_key` from `tasks` only with advertised `task` or
`task-forecast`. `identity_basis: explicit_task_selection` leaves current-task
correlation and turn usage unavailable. Only `current_task_correlation: matched`
with `receipt_scope: current_task_completed_turns` identifies completed turns
of this task. Current-turn usage is provisional. With `receipt_scope: local_history`,
a historical receipt does not identify the
current task or prove the active model or effort. Do not attribute it to the
active agent without a verified task binding.

## Evidence

Keep report status. Missing or unflushed counts stay unknown. Preserve
`null` and `unknown`.
Report observed model names and reasoning effort as returned.
Verify model, effort and primary role pins. Effective tier needs structured requested
and effective values. Count cached input in input, reasoning in output and
cache writes separately. Claude transcripts lack reasoning counts. Separate
token shares, estimates and official quota.
Keep `potential_savings: unmeasured` until independent exact
[comparisons](references/optimization.md#efficiency-work-and-experiments) on equivalent accepted work.

Use sanitized local state or an explicitly enabled read-only ledger.
Reject caller paths, prompts, raw IDs and metadata.
Never inspect, print, search, or ingest Codex rollout
transcripts. Never expose IDs, bindings, hashes, paths, prompts, responses,
raw errors or RPC bodies. `CODEX_THREAD_ID` alone is not an official ownership proof.
Without documented recovery evidence keep `ownership_unavailable`.
Missing data permits no retries, delegation or model/effort changes.

## Reference

Skip routine preflight. If MCP history is unavailable, use the
[bundled CLI](references/optimization.md#telemetry-preflight) only from host-owned
`PLUGIN_ROOT` (Codex) or `CLAUDE_PLUGIN_ROOT` (Claude).
Preserve [test diagnostics](references/optimization.md#native-test-report-output),
exit status and benchmark conditions. For required
[lifecycle checks](references/optimization.md#task-lifecycle-checks), record
skills and evidence at start, continuation and compaction.
For [schema changes](references/optimization.md#tool-discovery-and-loaded-session-state),
[opt-in policy](references/optimization.md#active-efficiency-policy) or specialist work,
see [references/optimization.md](references/optimization.md) and do not load the
whole reference.
