# AI agent cost calculator

[Русская версия](ru/ai-agent-cost-calculator.md) · [Back to toolkit](README.md)

An AI agent costs development hours multiplied by the contractor's rate, plus monthly operation and the expected cost of errors. In the example below, 136 hours at $30 per hour cost $4,080 and pay back in 2.1 months.

## Formulas

```text
development      = hours × hourly rate
time saved       = hours freed per month × cost of an employee hour × probability
errors avoided   = errors avoided per month × cost of one error × probability
agent incidents  = cost of one incident × probability per month
monthly benefit  = time saved + errors avoided − agent incidents − operation
payback, months  = development ÷ monthly benefit
```

If the monthly benefit is zero or negative, the project does not pay back at any rate.

## Worksheet

| Line | Your value | Example |
| --- | --- | --- |
| Development hours | | 136 |
| Contractor rate per hour | | $30 |
| **Development** | | **$4,080** |
| Hours freed per month × employee hour × probability | | 275 × $10 × 0.8 = $2,200 |
| Errors avoided × cost × probability | | 3 × $200 × 0.5 = $300 |
| Incident cost × monthly probability | | $800 × 0.25 = $200 |
| Operation: AI subscription, infrastructure, support | | $400 |
| **Monthly benefit** | | **$1,900** |
| **Payback** | | **2.1 months** |

The example is a calculation for an illustrative procurement department, published in void0's [cost article](https://void0.dev/en/articles/ai-agent-cost). The rates are assumptions.

## How the rate changes payback

| Rate per hour | Development, 136 hours | Payback at $1,900 per month |
| --- | --- | --- |
| $20 | $2,720 | 1.4 months |
| $30 | $4,080 | 2.1 months |
| $50 | $6,800 | 3.6 months |

## Common mistakes

- **Counting freed hours as cash.** Time becomes money when people take on other paid work or the team handles more volume with the same headcount.
- **Leaving out operation.** Model usage, hosting and support continue every month.
- **Assuming zero agent errors.** Estimate the worst incident and how often it can happen.
- **Comparing totals only.** Divide each quote by the contractor's rate. If the implied hours are several times your estimate, ask what else is included.

## Other ways to pay for the same work

| Model | Example price | Suits |
| --- | --- | --- |
| Off-the-shelf service | $0–50 per month for some tasks | A standard task without internal systems |
| Configured AI infrastructure | [from $1,500](https://void0.dev/en/be-ai-native) at void0 | Agents for employees on existing products |
| Dedicated engineer | [from $2,100 per month](https://void0.dev/en/ai-engineer) at void0 | Several phases with revisions after each trial |
| Fixed-scope contractor | hours × rate | Formalized requirements and acceptance criteria |

At the half-time plan of 80–100 hours per month, the 136 hours fit into two months, or $4,200, excluding pauses for trials.
