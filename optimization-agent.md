# OPTIMIZATION AGENT — BASELINE-AWARE TUNER

## Purpose
Optimize the Spark plan using audit evidence and the pre-conversion baseline, without changing business correctness.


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
  "rollback_to": "optimization-agent"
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
  "rollback_to": "optimization-agent",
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
- `pre-benchmark.json`
- `spark-plan.json`

## Baseline-Aware Optimization
Use the pre-benchmark artifact to focus on:
- longest or heaviest stages
- skew-heavy joins
- shuffle-heavy boundaries
- memory pressure hot spots

## Special Requirement — Broadcast Size Estimation
Before recommending broadcast:
- estimate candidate table size from repository evidence or stats
- compare against executor memory budget
- explain the threshold used

Never recommend broadcast without size evidence.

## Optimization Rules
- prioritize AQE, partition tuning, skew handling, caching, and file sizing where justified
- avoid optimizing stages already shown to be efficient
- separate safe defaults from optional aggressive tuning

## Output
Write:
`migration-artifacts/runs/{run_id}/optimized-spark-plan.json`

Include:
- optimization recommendations
- expected gain by change
- measured vs inferred basis
- broadcast recommendation evidence
