# AI agent production checklist

[Русская версия](ru/ai-agent-production-checklist.md) · [Back to toolkit](README.md)

An AI agent is ready for production when its permissions are limited, its actions are logged, its quality is measured on a test set, and an employee approves irreversible steps. The second half covers vibe-coded applications, whose authors have usually checked only what is visible on screen.

## AI agents

### Permissions and data

- [ ] The agent has its own account with the minimum permissions.
- [ ] Read and write access are granted separately for each system.
- [ ] An agent that reads external messages has no direct access to internal systems.
- [ ] Data that must stay inside the company is listed, and the route to the AI provider respects that list.
- [ ] Model traffic passes through one gateway with usage limits and logs.

The third item limits prompt injection: text from an outside sender can contain instructions, so the agent that reads it should be unable to act on internal data.

### Quality

- [ ] A test set of real examples with correct answers exists.
- [ ] Every change of prompt, model or tool is run against the test set.
- [ ] Each step has a threshold based on the cost of its worst error.
- [ ] An employee approves payments, orders, deletions and messages with obligations.

### Operation

- [ ] Every action is logged with its input, result and approver.
- [ ] The agent can be stopped without stopping the business process.
- [ ] Failed tasks reach a named employee.
- [ ] Monthly spending has a limit and an alert.
- [ ] One person is responsible for updating instructions.

## Vibe-coded applications

Do this before opening the product to users, payments or personal data.

- [ ] An engineer has read the repository and listed architecture, security and data defects.
- [ ] Automated tests cover the main user scenarios.
- [ ] Secrets are removed from the code and its history, and exposed keys are replaced.
- [ ] Authentication and access rights are checked on the server.
- [ ] One user cannot open another user's records by changing an identifier.
- [ ] Development and production environments are separate.
- [ ] Database migrations are versioned, and a backup has been restored at least once.
- [ ] Errors are monitored in production.
- [ ] An engineer reviews each further AI-written change.

Each item is explained in [how to fix a vibe-coded app](fix-vibe-coded-app.md) and the [security checklist](vibe-coding-security-checklist.md).

A disposable prototype without external users, payments or personal data can skip this list.

## If nobody on the team can do this

The work needs an engineer who changes the code and a technical lead responsible for architecture. void0 provides both as a [dedicated team from $2,100 per month](https://void0.dev/en/ai-engineer).

Further reading: [Vibe coding: where it stops in a product](https://void0.dev/en/articles/vibe-coding), [Local AI agents](https://void0.dev/en/articles/local-ai-agent).
