# AI agent requirements template

[Русская версия](ru/ai-agent-requirements-template.md) · [Back to toolkit](README.md)

Send this document to several contractors to receive quotes you can compare. It describes the process, the limits on the agent and the acceptance criteria, and asks for an estimate in hours. Copy everything below the line and replace the text in brackets.

---

## 1. Context

- **Company and team:** [what the company does, who performs the process]
- **Goal:** [the metric to change, from which value to which value]
- **Out of scope:** [what this project does not cover]

## 2. Current process

| Step | Who | System | Minutes | Typical errors |
| --- | --- | --- | --- | --- |
| [1] | | | | |
| [2] | | | | |

Volume: [operations per month]. Peak: [operations per day].

## 3. Target process

| Step | Agent or employee | Input | Output | Approval required |
| --- | --- | --- | --- | --- |
| [1] | | | | yes / no |
| [2] | | | | yes / no |

The agent hands the task to an employee when: [low confidence, missing data, an amount above a limit, a complaint].

## 4. Data and permissions

| System | Read | Write | Data class | May be sent to an external AI provider |
| --- | --- | --- | --- | --- |
| [CRM] | | | | yes / no |
| [Email] | | | | yes / no |

- The agent uses its own account with the minimum permissions.
- Actions that cannot be undone require approval by: [role].
- Every action is logged with time, input, result and the employee who approved it.

## 5. Quality and acceptance

- **Test set:** [number] real examples with correct answers, prepared by [role].
- **Threshold per step:** [for example, share of fields extracted correctly].
- **Worst acceptable error:** [description and who catches it].
- **Trial:** [one or two weeks] on real tasks before acceptance.

## 6. Operation

- Monthly budget for models and infrastructure: [amount].
- Who updates instructions and prompts after handover: [role].
- Where code, prompts and logs are stored, and who owns them: [answer].

## 7. What to include in the quote

1. Hours for every phase and automation point.
2. Hourly rate and the total.
3. Expected monthly running cost.
4. Main risk of every phase and how it is reduced.
5. What is delivered at the end of each phase and how it is accepted.

---

## See a completed example

void0 publishes a sample [roadmap](https://void0.dev/en/consult/example/roadmap) and [architecture](https://void0.dev/en/consult/example/architecture) for a procurement department. To have these documents prepared for your company, see the [$450 consultation](https://void0.dev/en/consult).
