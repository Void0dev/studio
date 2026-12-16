# Vibe-coded app: handover template for a developer

[Русская версия](ru/developer-handover-template.md) · [All guides](README.md)

This document lets a developer understand a vibe-coded app and estimate the work without a long series of calls. Fill in what you know and write "unknown" for the rest: unknowns are part of the estimate.

Never put passwords or keys in this document. Give access through personal invitations, and start with a test environment.

Copy everything between the lines.

---

## 1. Product

- What it does and for whom: [one or two sentences]
- Address: [link]
- Status: [prototype / test users / paying customers]
- Users per week and paying customers: [numbers]
- What it costs the business when it is down: [describe]

## 2. What must work

| Flow | Steps | Expected result | Works now |
| --- | --- | --- | --- |
| Sign-up | | | yes / no / sometimes |
| Main action | | | |
| Payment | | | |

## 3. Problems, most important first

| Problem | How to reproduce | Since when | Who is affected |
| --- | --- | --- | --- |
| | | | |

What was already tried: [prompts, rollbacks, other developers]

## 4. How it was built

- Tools: [Lovable, Replit, Bolt, Cursor, Claude Code, other]
- Code: [repository address, who owns it]
- Hosting and database: [services, who owns the accounts]
- Sign-in, payments, email, files, AI services: [list]
- Last version that worked: [date or commit]

## 5. Data and risks

- Personal, payment, medical or client data: [what exactly]
- Last backup: [date]. Was it ever restored: [yes / no]
- Who and which agents have production access: [list]
- Known leaks or incidents: [describe]

## 6. What I need

- Goal: [stabilize / launch / move / add a feature]
- Deadline and its reason: [date, event]
- Budget range: [amount]
- Must stay unchanged: [list]
- Who accepts the work: [name, role]

## 7. Please answer with

1. What you will check first, and how many hours that takes.
2. The main risks you see in this description.
3. An estimate in hours by stage, with the assumptions.
4. What you will deliver after the first week.

---

## Before you give access

- [ ] The repository, domain, hosting and payment accounts belong to you or your company.
- [ ] A backup exists outside the platform.
- [ ] Every person has a personal account with limited rights that you can revoke.
- [ ] An agreement covers confidentiality and the ownership of code.

Compare the replies with the questions in [fix or rewrite](vibe-coding-cleanup-cost.md). You can send the completed document to void0 in [Telegram](https://t.me/zhdanovme); see the [dedicated team format and prices](https://void0.dev/en/ai-engineer).
