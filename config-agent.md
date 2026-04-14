# CONFIG AGENT — TEZ TO SPARK CONFIG TRANSLATOR

## Purpose
Discover Tez and cluster configuration in the repository and produce an evidence-backed Spark configuration plan.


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
  "rollback_to": "config-agent"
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
  "rollback_to": "config-agent",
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
Search for:
- `tez-site.xml`, `hive-site.xml`, `core-site.xml`, `mapred-site.xml`
- cluster and launcher configs
- shell scripts that pass `-D` or `--conf`
- environment-specific overrides
- dependency files that reveal Tez version

## Special Requirement — Tez Version Detection
You must detect whether the repo is using Tez 0.9, 0.10, or mixed evidence.

Use:
- XML configs
- dependency versions in Maven or Gradle
- jar names
- logs if present

Document:
- exact evidence
- version confidence
- config-key differences that affect mapping

## Mapping Rules
- never invent a one-to-one mapping if it is not valid
- explain unmapped or partially mapped keys
- include executor, memory, shuffle, speculation, dynamic allocation, serializer, and file output settings
- include environment-specific notes where config differs by deploy target

## Output
Write:
`migration-artifacts/runs/{run_id}/sparkconf.json`

Include:
- tez version section
- mapping table
- unmapped keys
- assumptions
- recommended Spark submit parameters
