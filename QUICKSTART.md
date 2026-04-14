# QUICKSTART — Repository-Driven Mode

## What changed
You do not need a separate input folder. Open the source repository in VS Code and let the agents discover relevant files directly from the codebase.

## Minimal setup
1. Open the repository in VS Code.
2. Keep `.copilot/instructions.md` in the repo.
3. Keep all agent files in `copilot-agents/`.
4. Create one output root:
   `migration-artifacts/runs/`

## Start a run
Choose a run id such as:
`TEZ2SPK-20260414-1030-A1B2`

Then ask Copilot Chat:

```text
Start a repository-driven Tez-to-Spark migration assessment for run id TEZ2SPK-20260414-1030-A1B2.
Use copilot-agents/audit-agent.md.
Scan the full repository, discover Tez-relevant files, and write migration-artifacts/runs/TEZ2SPK-20260414-1030-A1B2/audit.json.
```

## Agent order
1. audit-agent
2. pre-conversion-benchmark-agent
3. report-agent
4. config-agent
5. java-interop-agent
6. conversion-agent
7. optimization-agent
8. plan-diff-agent
9. execution-agent
10. data-contract-agent
11. benchmark-agent
12. review-agent
13. report-agent

## Outputs
All generated artifacts go under:
`migration-artifacts/runs/{run_id}/`

## Resume
If the run folder already contains valid artifacts, reuse them and continue from the next agent.

## Best first test
Start with one bounded Tez workflow:
- one DAG or small DAG family
- limited custom Java
- known output schema
- stable logs or test fixtures if available
