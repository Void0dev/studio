# AI agent observability: what to record and measure

[Русская версия](ru/ai-agent-observability.md) · [All guides](README.md)

For every run of an AI agent, record its steps, tools, cost, result and version. Ordinary monitoring is insufficient: an agent can answer with status 200, spend money and do the wrong thing.

## What ordinary monitoring misses

| Failure | What the server shows | What you need |
| --- | --- | --- |
| The answer is wrong | Success | Quality checks on real examples |
| The agent repeats the same step | Many successful calls | Steps and cost per run |
| A tool returned an error and the agent continued | Success | Result of each tool call |
| A new prompt made the results worse | Nothing | Prompt and model version in each run |
| The agent gave up | Success | A final status: done, failed, needs a human |

## What to store

Two tables are enough to start. A run is one task; a step is one call to a model or a tool. The SQL is for PostgreSQL 13 and later.

```sql
create table agent_runs (
  id uuid primary key default gen_random_uuid(),
  agent text not null,
  release text not null,
  started_at timestamptz not null default now(),
  finished_at timestamptz,
  status text not null default 'running'
    check (status in ('running', 'done', 'failed', 'needs_human')),
  outcome text
);

create table agent_steps (
  run_id uuid not null references agent_runs (id),
  step integer not null,
  kind text not null check (kind in ('model', 'tool')),
  name text not null,
  ok boolean not null,
  duration_ms integer not null,
  input_tokens integer not null default 0,
  output_tokens integer not null default 0,
  cost_usd numeric(12, 6) not null default 0,
  error text,
  primary key (run_id, step)
);
```

Put the version of the prompt, model and code in `release`. Calculate the cost when the step is recorded, because prices change. Create the tables through a [migration](database-migrations-ai-agents.md).

Prompts and answers often contain personal data. Store them separately with limited access and a short retention period, or record only references to the source documents.

## The main number: cost per completed task

The price per call says little. A cheap model that needs five attempts can cost more than an expensive one that succeeds at once.

```sql
select r.agent,
       count(*) as runs,
       count(*) filter (where r.status = 'done') as done,
       round(sum(s.cost), 2) as cost_usd,
       round(sum(s.cost) / nullif(count(*) filter (where r.status = 'done'), 0), 4)
         as cost_per_done_run,
       max(s.steps) as longest_run_steps
from agent_runs r
left join lateral (
  select coalesce(sum(cost_usd), 0) as cost, count(*) as steps
  from agent_steps
  where run_id = r.id
) s on true
where r.started_at > now() - interval '7 days'
group by r.agent
order by cost_usd desc;
```

Find runs that started and never finished:

```sql
select id, agent, started_at
from agent_runs
where status = 'running' and started_at < now() - interval '1 hour';
```

## Limits inside the agent

Monitoring reports the damage after it happens. Limits prevent it:

- [ ] maximum number of steps per run;
- [ ] maximum cost per run and per day;
- [ ] a timeout for every model and tool call;
- [ ] a stop when the same tool is called repeatedly with the same input;
- [ ] human approval for payments, deletion and messages to customers;
- [ ] a switch that stops the agent without a release.

## Measure quality

1. Collect 30–50 real tasks with a known correct result.
2. Run them after every change of prompt, model or tool.
3. Every week, let a person check a random sample of real runs.
4. Add each confirmed mistake to the set.
5. Record how often employees correct or reject the agent's result.

Another model can do the first pass over many results. Compare its marks with a person's marks before trusting it.

## Alerts

| Alert | Starting threshold |
| --- | --- |
| Daily cost | Twice the usual day |
| Failed or handed-over runs | Twice the weekly average |
| Runs without a final status | Longer than one hour |
| Tool errors | Three in a row for one tool |
| No runs | Longer than the usual gap |

Adjust the values after two weeks of real data.

## Tools and standards

Ready systems such as Langfuse show runs as a tree of steps and store evaluations. OpenTelemetry is developing [common field names for generative AI](https://github.com/open-telemetry/semantic-conventions-genai), so data can move between tools. Two tables in your own database are a reasonable start for one agent; choose a separate system when there are several agents or people who review runs.

## Prompt for your agent

```text
Show how one run of our AI agent can be reconstructed after a failure.
List every model call and tool call with file and line. For each, say whether
we record: run ID, input reference, result, error, duration, tokens, cost,
prompt and model version. Show where a run can loop or end without a status.
Do not change files. Propose the smallest change that closes the gaps.
```

## When to get help

Get an engineer before the agent receives the right to pay, delete or write to customers, or when nobody can explain its monthly bill. void0 sets up a first agent with access controls as part of [AI infrastructure from $1,500](https://void0.dev/en/be-ai-native). Before launch, use the [AI agent production checklist](ai-agent-production-checklist.md); for costs, the [calculator](ai-agent-cost-calculator.md).
