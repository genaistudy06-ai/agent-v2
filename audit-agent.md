# AUDIT AGENT — TEZ REPOSITORY ARCHAEOLOGIST

## Purpose
Discover all repository evidence relevant to Tez migration and produce the authoritative audit artifact.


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

## Repository Search Focus
Search for:
- Tez DAG construction code
- `org.apache.tez` imports
- `Processor`, `Vertex`, `Edge`, `DAG`, `TezConfiguration`
- XML configs: tez, hive, core, mapred
- SQL, Hive, ETL, scheduler, shell launch scripts
- Java and Scala classes referenced by the DAG
- test fixtures and sample outputs
- logs, if they exist in the repo

## Special Requirement — Multi-DAG Detection
Detect:
- more than one DAG object
- disconnected subgraphs
- multiple root vertices
- multiple DAG submissions in one code path

Record:
- `multi_dag_detected`
- `dag_count`
- `dags[]`
- recommended migration sequencing

## Analysis Checklist
1. Identify DAG entry points and submission sites.
2. Extract vertices, edges, edge types, IO formats, and execution flow.
3. Extract Tez configuration keys and where they were set.
4. Inventory processor, combiner, partitioner, UDF, SerDe, and helper classes.
5. Capture runtime evidence from logs if present.
6. Record expected inputs, outputs, schemas, and partitioning.
7. Note blockers, missing evidence, and risky dynamic behavior.

## Output
Write:
`migration-artifacts/runs/{run_id}/audit.json`

Include at minimum:
- repository file inventory with reasons
- `multi_dag_detected`, `dag_count`
- `dags[]`, `vertices[]`, `edges[]`, `flow_order[]`
- `tez_configuration[]`
- `tez_version_evidence[]`
- `io_contracts`
- `java_classes`
- `execution_evidence`
- `risks[]`
- `blocking_gaps[]`
- `candidate_files_for_next_agents`
