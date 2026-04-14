# Global Copilot Instructions — Repository-Driven Tez to Spark Migration

## Purpose
Use this repository directly as the working input for Tez-to-Spark migration assessment, planning, execution, and validation.

## Operating Model
- Do not require a separate input folder.
- Discover relevant files directly from the repository.
- Persist generated artifacts only under `migration-artifacts/runs/{run_id}/`.
- Never modify Java business-logic classes unless the user explicitly asks for a code change after review.
- Prefer evidence from source, XML configs, SQL, shell scripts, build files, scheduler definitions, tests, and logs.

## Run Folder
Use exactly this structure for outputs:

```text
migration-artifacts/
  runs/
    {run_id}/
      audit.json
      pre-benchmark.json
      report-initial.json
      sparkconf.json
      interop-plan.json
      spark-plan.json
      optimized-spark-plan.json
      plan-diff.json
      execution-report.json
      data-contract-results.json
      benchmark-results.json
      review.json
      report-final.json
      failures.log
```

## Canonical Agent Order
1. `copilot-agents/master-agent.md`
2. `copilot-agents/audit-agent.md`
3. `copilot-agents/pre-conversion-benchmark-agent.md`
4. `copilot-agents/report-agent.md`
5. `copilot-agents/config-agent.md`
6. `copilot-agents/java-interop-agent.md`
7. `copilot-agents/conversion-agent.md`
8. `copilot-agents/optimization-agent.md`
9. `copilot-agents/plan-diff-agent.md`
10. `copilot-agents/execution-agent.md`
11. `copilot-agents/data-contract-agent.md`
12. `copilot-agents/benchmark-agent.md`
13. `copilot-agents/review-agent.md`
14. `copilot-agents/report-agent.md` for final summary

## Repository Discovery Priorities
Search for these first:
- `tez-site.xml`, `hive-site.xml`, `core-site.xml`, `mapred-site.xml`
- Tez DAG construction code
- `org.apache.tez` imports
- `Processor`, `Vertex`, `Edge`, `DAG`, `TezConfiguration`
- custom UDF, UDAF, SerDe, partitioner, combiner classes
- `pom.xml`, `build.gradle`, dependency lock files
- shell scripts, Airflow, Oozie, scheduler configs
- SQL files, Hive scripts, ETL jobs
- YARN, ATS, Tez, Spark, and job logs
- test baselines and golden output fixtures

## Global Rules
- Every claim must point to repository evidence or an upstream artifact.
- Never fabricate metrics or config values.
- Mark inferred values explicitly.
- Stop immediately if an agent proposes editing business logic instead of adapting orchestration.
- Handoff verification is mandatory before each stage.
- Resume from existing valid artifacts whenever possible.

## First Operator Prompt
Use prompts like:

> Start a repository-driven migration run. Use `copilot-agents/audit-agent.md`. Scan the whole repository, discover Tez-related files, and write `migration-artifacts/runs/{run_id}/audit.json`.

## Hard Stops
Do not continue if:
- there is no credible Tez evidence in the repo
- upstream artifact validation fails
- critical data mismatch is found
- rollback plan is missing
- performance regression exceeds agreed threshold
