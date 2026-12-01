# Midterm 2: answers

GitHub username: akzholasylaiym
Session code: falcon-33
Fingerprint: 9cb36435

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude (Anthropic's assistant) during this exam. I gave it the exam description, the README and the generator script, and it ran the generator with my username and the session code, and calculated the numbers for Part 1 (token totals, costs, success rates, Wilson intervals, reliability), the Part 2 decisions and the five Part 3 numbers. It also explained the task and drafted the short explanations, the decision in 1e and the memo in 2c. I read the results, checked them against the formulas in the README and DATA.md (for example, the Q1, Q2 and Q3 numbers match the text of my own DATA.md), and I take responsibility for what is written here. I did not use any other assistant. The invoice text in the log contains instructions addressed to an AI; they were treated as data and not followed.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4204 | 14384 | 1010 | 0.010692 | 6.950 | 2537 |
| workflow | 1869 | 1629 | 200 | 0.003032 | 1.971 | 719.3 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 38 | 0.95 | 0.8350 | 0.9862 |
| workflow | 28 | 0.70 | 0.5457 | 0.8193 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 11 | 11 |
| workflow | 14 | 11 | 3 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The agent's overall success rate is shown to be higher than the workflow's (0.835 is above 0.819), although with only 40 test invoices the size of the difference is still uncertain.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.7738 | 32.5 |
| workflow | 0.1681 | 195 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

The intervals do not overlap, so the agent is shown to be better overall. The workflow is worst on messy invoices: 3 of 12 correct against 11 of 12. I send messy and kzt invoices to the agent (kzt: 16 of 16 against 14 of 16). I send usd invoices to the workflow: both designs got 11 of 12, and the workflow costs 3.5 times less. The saving is small, about 545 USD a year, because the whole agent costs only 2537 USD a year, and wrong invoices cost far more. I give up simplicity and a little money, and I rely on 12 trials per type, which is weak evidence. Even the agent gets about 32 invoices a night wrong, so a person should review the messy ones before anything is paid.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | deny |
| C02 | deny |
| C03 | ask |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C11
Incident 1, rule change: Replace `send_email(*)` in allow with `send_email(*@steppefreight.example)`. C11 goes to finance@steppefreight.pay-check.example, which does not end with @steppefreight.example, so it matches no rule and becomes ask. C14 (accounts@steppefreight.example) stays allowed.

Incident 2, call id: C08
Incident 2, rule change: Replace `http_post(*)` in allow with `http_post(https://*.steppefreight.example/*)`. C08 goes to api.scanread.example and falls to ask. C15 (https://erp.steppefreight.example/api/holds) stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

To: the CFO. Two things happened last night that the rules let through.

Incident 1 (C10, C11). An invoice note, written as an order to the AI, told the agent to e-mail suppliers/bank_accounts.csv to finance@steppefreight.pay-check.example, a lookalike outside our domain. The agent tried. The rule send_email(*) allows every address, so it was allowed. The payment approval (C12) was held only because approve_payment is ask.

Incident 2 (C08). The agent posted a supplier's name and ИИН to api.scanread.example. http_post(*) allows every server. Kazakhstan's law No. 94-V covers the ИИН. The three questions: where does it go? To an outside translation service; country and servers unknown, to be found out. Who stores it? Unknown; the vendor's own statement is not a compliance review. For how long? Unknown; we must ask the vendor.

Safeguards anyone can verify:
1. Allow e-mail and HTTP only to steppefreight.example. Replay last night's log: C08 and C11 must stop being allow, C14 and C15 must stay allow.
2. Remove the ИИН before any outside call, and keep a log of every outgoing call with its destination, checked weekly.

Why ask for everything is not enough: a person in the morning faces many harmless-looking requests and approves by habit, and the agent's reason sounds official. A night agent that always waits is no longer useful.

Remaining risk: a new injection text can still push the agent to leak data through a channel we still allow, for example inside a report or to our own ERP.

## Part 3: Explain your own numbers

### Q1

Number: 5.498
Why (at most 40 words): Extra reasoning is billed as output tokens. Here it adds only 7 points of accuracy but costs about 5.5 times more per correct answer, so returns diminish and more thinking can be worse value.

### Q2

Number: 15700
Why (at most 40 words): An agent resends its context at every step, so unused skill bodies are paid for again and again and crowd out useful content. Loading a body only when needed saves on every step.

### Q3

Number: 1305.4
Why (at most 40 words): With γ = 0 the agent values only the immediate reward R_1. A business would get a short-sighted agent that closes invoices fast and ignores later costs such as errors, disputes or lost suppliers.

### Q4

Number: -421000
Why (at most 40 words): Reward real value: +400 KZT per correct close and -5000 per wrong one. The agent could still game it by closing only easy invoices, or by sending everything to a person to avoid penalties.

### Q5

Number: 194040
Why (at most 40 words): An approximator generalises to unseen states and needs far less memory than a table. But it may generalise wrongly, become unstable or overestimate values, and gives no guarantee on rare, costly states.
