# Vibe coding cleanup: fix or rewrite, and what it costs

[Русская версия](ru/vibe-coding-cleanup-cost.md) · [All guides](README.md)

Fix the app if its main flow works and the data structure makes sense. Rewrite a part when its behavior cannot be explained or tested. The cost is the hours for an audit, stabilization and defects, multiplied by the rate, so ask for an audit before accepting a total price.

## Fix or rewrite

Answer for each part: sign-in, main function, payments, admin.

| Question | Points to fixing | Points to rewriting |
| --- | --- | --- |
| Does the main flow work? | Yes, with defects | No, or different every time |
| Does the data structure match the business? | Mostly | Key facts are missing or contradictory |
| Can the code run outside the builder? | Yes | Only with replacement of most services |
| Can behavior be covered by tests? | Yes | Nobody can say what is correct |
| How many places contain the same rule? | A few | It is copied throughout the app |
| Is the technology common? | Yes | Nobody can be found to maintain it |

A full rewrite also has a price: months with two systems, data transfer, and lost rules that existed only in the old code. Replacing one part at a time keeps the product working.

## Estimate the work

| Work | Hours | Result |
| --- | --- | --- |
| Audit | | List of defects with severity and a fix-or-rewrite decision |
| Safety: backups, secrets, access | | Data can be restored, access is closed |
| Tests for 3–5 main flows | | Breakage is visible before release |
| Critical defects | | Payments, data and sign-in work |
| Separate environments and monitoring | | Releases can be undone, errors are reported |
| Parts to rewrite | | Agreed behavior passes the tests |
| **Total × hourly rate** | | |

Illustration with assumed numbers: 70 hours at $30 is $2,100; 160 hours at $30 is $4,800. The audit replaces the assumption with an estimate for your code.

## Which help to hire

| Option | Suits |
| --- | --- |
| A few hours of a freelancer | One reproducible defect, no sensitive data |
| Paid audit | You don't know the extent of the problems |
| Fixed-price project | Defects are listed and acceptance is agreed |
| Monthly engineer with a technical lead | Stabilization and new features have to continue together |

## Questions for a cleanup specialist

1. What will you check before naming a price?
2. Which parts would you keep, and why?
3. How will you save the current code and data before the first change?
4. Which tests will exist after the first week?
5. How will you use AI, and who reads the code it writes?
6. What do I receive if we stop after the audit?

Be careful with an offer to rewrite everything from someone who has not opened the repository, and with a fixed price for "all bugs".

## What void0 offers

A [dedicated team](https://void0.dev/en/ai-engineer): a mid-level or stronger engineer, a part-time CTO with 15 years of experience, and QA on demand.

- Half-time costs from $2,100 per month for 80–100 engineer hours; full-time costs from $3,900 for 160–200 hours.
- The minimum term is one month.
- Work starts within a week if a suitable engineer is available, and within two weeks otherwise.
- A separate audit is priced by estimate.

void0 is a poor fit for a single small defect: a freelancer will cost less. If you only need an answer whether the product should be built at all, talk to customers before paying for cleanup.

Prepare the [handover document](developer-handover-template.md) and send it to several candidates to compare their estimates.
