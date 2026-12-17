# How to fix a vibe-coded app that keeps breaking

[Русская версия](ru/fix-vibe-coded-app.md) · [All guides](README.md)

To stabilize a vibe-coded app, stop adding features, save a working version, protect the main user flows with tests, and then fix one cause at a time. Each new prompt on top of a broken state adds changes nobody has checked.

## Find your situation

| What you see | Start here |
| --- | --- |
| Every fix breaks something else | Steps 1–6 below |
| Data disappeared or the agent deleted it | [Recover a deleted database](ai-agent-deleted-production-database.md) |
| Customers pay but get no access | [Stripe webhook not working](stripe-webhook-not-working.md) |
| A key or password was exposed | [Leaked API key](leaked-api-key.md) |
| Users may see each other's data | [Supabase RLS check](supabase-rls-disabled.md) |
| Releases break the app or depend on a script | [Deploy scripts and what to use instead](ai-agent-deploy-scripts.md) |
| You learn about failures from customers | [Observability for a small app](observability-for-small-apps.md) |
| It became slow with real users | [Slow app](slow-vibe-coded-app.md) |

## Why fixes break other features

- The same rule is written in several places, and the agent changes one of them.
- A long chat no longer contains the decisions made at the start.
- The agent changes more files than the task needs.
- No automated test reports that an old feature stopped working.

## Six steps to a stable version

### 1. Freeze

Pause new features and automatic deployments. Write down what is broken, for whom and since when.

### 2. Save the code and the data

Code and data are saved separately: returning to an old commit does not restore a database.

```bash
git add -A && git commit -m "Snapshot before stabilization"
git tag before-stabilization
git switch -c stabilization
```

Before `git add -A`, check that `.env` is listed in `.gitignore`. Export the database as a file as well; the command is in the [recovery guide](ai-agent-deleted-production-database.md).

### 3. Return to the last working version

If yesterday's version worked, deploying it is usually faster than repairing today's. Check first whether the database structure changed in between: old code may not work with a new structure.

### 4. List three to five flows that must work

For most products these are sign-up, sign-in, the main action, payment and access after payment. Write each as steps with an expected result.

### 5. Cover those flows with tests

Give the agent this prompt:

```text
Write end-to-end tests for the flows below. Do not change application code.
Run the tests and show the output. If a test fails, report the failure and
do not weaken the test.
Flows: [paste your list]
```

Then break one flow on purpose and run the tests. A test that still passes is not checking anything.

### 6. Fix one cause at a time

Start a new chat for each defect:

```text
Symptom: [what happens]
Expected: [what should happen]
Steps to reproduce: [1, 2, 3]
Find the root cause and show the evidence in the code. Do not edit files yet.
List every place that contains the same logic.
Propose the smallest change and the files it touches.
```

Approve the change, run all tests, commit, and only then take the next defect. After two failed attempts, undo the changes and return to the diagnosis.

## Rules file for the agent

Put this in the instruction file your tool reads, such as `AGENTS.md` or `CLAUDE.md`:

```text
- Change only the files needed for the current task.
- Before editing, search for existing code that does the same thing.
- Run the tests after every change and show the result.
- Never delete or weaken a test to make it pass.
- Never run commands against the production database.
- Ask before changing the database structure, sign-in, permissions or payments.
- Never print secrets or put them in code.
```

A rules file reduces mistakes and does not enforce anything. Real limits come from permissions: the agent should not hold production credentials.

## When to bring in an engineer

Continue on your own if the app is a prototype, the data can be recreated and the defect is reproducible. Bring in an engineer when at least one of these is true:

- real customers pay or store personal data in the app;
- the same defect returned after two fixes;
- nobody can explain how permissions or payments work;
- there is no tested way to restore the data.

Prepare the [developer handover](developer-handover-template.md) first, and use [fix or rewrite](vibe-coding-cleanup-cost.md) to estimate the work. void0 takes such projects with a [dedicated engineer supervised by a part-time CTO](https://void0.dev/en/ai-engineer), from $2,100 per month.
