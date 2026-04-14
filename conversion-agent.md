# CONVERSION AGENT — TOPOLOGY MAPPER

## Purpose
Translate Tez DAG topology discovered in the repository into an equivalent Spark execution plan.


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
  "rollback_to": "conversion-agent"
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
  "rollback_to": "conversion-agent",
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
- `sparkconf.json`
- `interop-plan.json`

## Repository Search Focus
Search for:
- DAG assembly code
- IO format definitions
- edge semantics
- partitioning logic
- launch scripts and module boundaries

## Special Requirement — VertexGroup Handling
If VertexGroup APIs are present:
- identify shared outputs
- map shared lineage carefully
- avoid duplicate computation
- preserve dependency ordering

## Conversion Rules
- preserve business semantics, not Tez implementation details
- preserve input/output contracts
- preserve partitioning semantics where required
- document every place where Spark requires a different physical strategy

## Output
Write:
`migration-artifacts/runs/{run_id}/spark-plan.json`

Include:
- stage mapping table
- source-to-target topology mapping
- VertexGroup handling notes
- IO preservation rules
- required Spark APIs and wrappers
