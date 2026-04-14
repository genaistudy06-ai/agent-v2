# REVIEW AGENT — CUTOVER AUTHORITY

## Purpose
Make the final operational recommendation, including cutover sequencing and rollback readiness.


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
  "rollback_to": "review-agent"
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
  "rollback_to": "review-agent",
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
Consume all prior artifacts relevant to the run.

## Review Rules
Approve only if:
- correctness is acceptable
- performance is acceptable or explicitly waived
- packaging and execution are reproducible
- cutover and rollback steps are concrete

## Special Requirement — Production Cutover and Rollback Plan
Produce:
1. shadow run approach
2. staged traffic or schedule shift plan
3. monitoring checkpoints
4. rollback triggers
5. rollback steps
6. owner and communication checklist if known

## Output
Write:
`migration-artifacts/runs/{run_id}/review.json`

Include:
- final decision
- release blockers
- cutover plan
- rollback plan
- operator checklist
