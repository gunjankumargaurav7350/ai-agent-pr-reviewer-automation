# PR Checker with AI Agent

Automated Pull Request review assistant combining deterministic security/IaC diff rules with LLM summarization while requiring explicit human approval before merge.

![Architecture & Pipeline Flow](./docs/architecture-pipeline-flow.svg)

## Run Locally
```powershell
node tests/test-pr-agent.js
node scripts/pr-agent-reviewer.js tests/sample.diff
```

- [High-Level Design (HLD)](./docs/HLD.md)
- [Low-Level Design (LLD)](./docs/LLD.md)
