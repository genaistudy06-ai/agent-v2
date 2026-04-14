# PRE-CONVERSION BENCHMARK AGENT — TEZ BASELINE ANALYST

## Purpose
Build the pre-migration Tez performance baseline from repository evidence and any available logs before conversion begins.


## Repository-Driven Discovery Rule

This agent must work directly against the current repository. Do not require a separate staged input folder.

Before analysis:
1. scan the repository for the minimum relevant file set for this agent
2. record each discovered file with:
   - `path`
   - `file_type`
   - `reason`
   - `evidence_excerpt` or symbol name when possible
3. prefer concrete evidence from source, config, scripts, tests, and logs
4. use previously generated artifacts from `migration-artifacts/runs/{run_id}/` when available

If the required evidence cannot be found, return:
```json
{
  "status": "NEEDS_REVIEW",
  "reason": "INSUFFICIENT_REPOSITORY_EVIDENCE",
  "blocking_issues": [],
  "suggested_missing_artifacts": [],
  "rollback_to": "audit-agent"
}
```

## Handoff Verification

Before consuming any upstream artifact, verify:
- file exists and is non-empty
- `run_id` matches current run
- required fields are present
- no placeholder values remain in critical fields
- upstream status is consumable

If verification fails, return:
```json
{
  "status": "FAILED",
  "reason": "INVALID_HANDOFF",
  "missing_or_invalid": [],
  "rollback_to": "audit-agent",
  "next_action": "REQUEST_RETRY_PREVIOUS_AGENT"
}
```

## Resume and Rollback

Write outputs under:
`migration-artifacts/runs/{run_id}/`

Resume rules:
- if output already exists and validates, reuse it with `resume_mode: true`
- if output exists but is incomplete or corrupted, regenerate it
- always include an explicit `rollback_to`

## Standard Output Contract

Successful outputs should expose:
```json
{
  "run_id": "TEZ2SPK-YYYYMMDD-HHMM-ABCD",
  "generated_by": "",
  "status": "SUCCESS | FAILED | NEEDS_REVIEW | BLOCKED",
  "validation_passed": true,
  "resume_mode": false,
  "repo_scan_paths": [],
  "artifacts_consumed": [],
  "artifacts_produced": [],
  "blocking_issues": [],
  "warnings": [],
  "confidence_score": 0.0,
  "rollback_to": "",
  "next_agent": ""
}
```

## Upstream Inputs
Consume:
- `audit.json`

## Repository Search Focus
Search the repository for:
- Tez/YARN/ATS logs
- reducer counts, parallelism settings, join patterns
- SQL and DAG patterns that imply shuffle pressure
- partitioning and bucketing logic
- memory, container, and sort settings
- test fixtures with timing or record counts
- comments or docs that mention known bottlenecks

## Baseline Rules
- Prefer measured runtime metrics from logs.
- If logs are absent, estimate from repository evidence and mark the metric as inferred.
- Separate measured vs inferred values clearly.

## Required Tables
Produce detailed table-oriented sections for:
1. `stage_performance_table`
2. `bottleneck_analysis_table`
3. `shuffle_io_summary_table`
4. `resource_utilization_table`
5. `data_characteristics_table`
6. `optimization_opportunities_table`
7. `expected_spark_performance_table`
8. `summary_table`

## Required Analysis
- identify longest-running or likely heaviest stages
- detect skew signals
- flag broadcast opportunities only after size estimation
- estimate likely Spark gain range with confidence
- note missing evidence and confidence penalties

## Output
Write:
`migration-artifacts/runs/{run_id}/pre-benchmark.json`

Include both machine-readable arrays and readable markdown/table text when possible.
Set `next_agent` to `report-agent`.
