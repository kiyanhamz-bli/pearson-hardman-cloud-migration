# Contributing and engineering workflow

Thank you for taking an interest in this project. The repository follows a documentation-first, incremental engineering workflow.

## Before changing anything

- Read the project charter and current-state documentation.
- Check the roadmap and open issues to avoid duplicating work.
- Keep changes scoped and explain the reason for architectural or security-impacting decisions.

## Branch and commit conventions

- Branches: `feat/<short-description>`, `fix/<short-description>`, `docs/<short-description>`, `infra/<short-description>`.
- Commits: use concise imperative messages, for example `docs: document current lab baseline`.
- Prefer small, reviewable commits.

## Documentation expectations

- Record assumptions and distinguish facts from proposals.
- Update diagrams and decision records when architecture changes.
- Include validation steps and observed results for implemented changes.
- Never describe a component as deployed or tested without evidence.

## Security

- Never commit passwords, tokens, private keys, certificates, connection strings or real personal/client data.
- Use placeholders in examples and provide a safe `.env.example` when needed.
- Report vulnerabilities privately to the repository owner rather than publishing exploit details in an issue.

## Pull requests

A pull request should include:
- Purpose and scope.
- Key design or implementation choices.
- Validation performed and results.
- Security, cost and operational impact.
- Documentation updates, where applicable.
