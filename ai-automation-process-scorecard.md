# AI automation process scorecard

[Русская версия](ru/ai-automation-process-scorecard.md) · [Back to toolkit](README.md)

A process is worth automating with AI when its monthly benefit, adjusted for risk, repays development and running costs before the process itself changes. This worksheet checks that in three steps: collect inputs, apply four stop conditions, rank what is left.

## Step 1. Collect the inputs

Fill one row per process. The figures come from your own records or from a week of measurement.

| Input | Process A | Process B | Process C |
| --- | --- | --- | --- |
| Operations per month | | | |
| Hours per operation | | | |
| Cost of an employee hour | | | |
| Share of operations with an error | | | |
| Average cost of one error | | | |
| Months until rules are likely to change | | | |
| Systems and data involved | | | |
| Who approves the result, and at which step | | | |

## Step 2. Apply the stop conditions

Leave the process manual if any answer is "yes".

- [ ] The operation is rare, and the possible saving is below the running cost.
- [ ] The rules will change before development pays back.
- [ ] An error is expensive, and an employee would see it only after the consequences.
- [ ] An existing service already does the job at an acceptable price.

The third condition can often be removed by adding an approval step before the irreversible action. Re-check the process after that change.

## Step 3. Rank the remaining processes

Calculate the payback for each process with the [cost calculator](ai-agent-cost-calculator.md), then order them by three rules:

1. **Cheap and safe first.** Begin where the agent uses external or public data and an employee sees every result.
2. **Internal systems second.** Add write access to a CRM or ERP after the first phase is accepted.
3. **One phase, one usable result.** Each phase ends with acceptance and one or two weeks of use on real tasks.

## Worked example: procurement department

This is the illustrative case from void0's public [sample roadmap](https://void0.dev/en/consult/example/roadmap).

| Phase | Result | Hours |
| --- | --- | --- |
| 1. Price requests | An employee uploads a specification; supplier prices appear in a table | 44 |
| 1.5. Voice agent | The agent calls suppliers and takes inbound calls | 16 |
| 2. Internal data | The agent finds low stock and assigns price requests | 32 |
| 3. Correspondence | All channels in one system, up to a draft purchase order | 44 |
| **Total** | | **136** |

Price requests come first because they use external data only. Stock data appears in phase 2, together with separation between the agent that reads internal systems and the agent that writes to suppliers.

## What the worksheet cannot tell you

Two values require implementation experience: the hours for each automation point, and the quality a model reaches on a specific step. Get them from a small trial on your own data or from an engineer who has built similar systems. void0 does this as a [$450 consultation](https://void0.dev/en/consult).

Further reading: [Which process to automate with AI](https://void0.dev/en/articles/which-process-to-automate-with-ai).
