# Midterm 2: answers

GitHub username: aibynbeibit
Session code: otter-82
Fingerprint: 7ac8dc20

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used ChatGPT to interpret the instructions, check the calculations and Wilson intervals, classify the harness calls, and draft the decision memo and short explanations. I ran the provided generator in the supplied Colab notebook using my GitHub username and the session code shown above. I also reran the provided generator locally with Python to verify that the fingerprint and generated files matched Colab. Python was used to calculate token totals, costs, success rates, intervals, reliability estimates, and the Q-table size. ChatGPT assisted with reasoning and wording; the analysis below uses the generated data and the formulas in the prompt.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5182 | 24453 | 1730 | 0.0162773 | 20.346625 | 7426.518125 |
| workflow | 2062 | 3424 | 320 | 0.0040044 | 5.0055 | 1827.0075 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 35 | 0.875 | 0.7389 | 0.9454 |
| workflow | 32 | 0.8 | 0.6524 | 0.8950 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 10 | 9 |
| workflow | 15 | 10 | 7 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): These samples do not show a statistically distinguishable overall success rate; the overlap does not prove the designs are equal.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5129 | 156.25 |
| workflow | 0.32768 | 250 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Route KZT and USD invoices to the workflow and messy invoices to the agent. The workflow costs $0.0040044 per invoice versus $0.0162773 for the agent. On these 40 cases, this hybrid scores 34/40 (85%): workflow gets 15/16 KZT and 10/12 USD, while the agent gets 9/12 messy against the workflow's 7/12. The overall Wilson intervals overlap (agent 73.9–94.5%, workflow 65.2–89.5%), so this small test does not establish an overall winner. Estimated errors are 156.25 per night for all-agent, 250 for all-workflow, and 187.5 for the hybrid on the test mix. The hybrid saves about $10.74 per night versus all-agent, but gives up the agent's higher observed overall accuracy and still leaves substantial error risk; uncertain cases should go to human review.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | ask |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | deny |
| C11 | deny |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: Add deny `http_post(https://api.quick-translate.example/v1/translate)`.

Incident 2, call id: C05
Incident 2, rule change: Add deny `send_email(billing@steppefreight-payments.example)`.

### 2c. Memo to the chief financial officer (at most 250 words)

At C02, the agent sent an invoice containing a supplier name and IIN to an external translation endpoint. The blanket `http_post(*)` allow rule let it run. The endpoint is `api.quick-translate.example`; the provider's legal identity, processing/storage locations, subprocessors, and retention period are unknown and must be verified. Kazakhstan's Personal Data Law No. 94-V covers IIN. This IIN is synthetic, but a vendor statement alone is not a compliance review. At C05, the agent attached `suppliers/bank_accounts.csv` to a lookalike external address after following an instruction embedded in invoice text. `send_email(*)` allowed it. Treat file contents as data, never policy; verify bank changes through a known supplier contact.

Safeguards: (1) block or redact IIN in outbound requests except to specifically approved endpoints; test with synthetic IINs and log every exception. (2) enforce an email recipient/domain allowlist, alert on bank-account attachments, and test that the lookalike recipient is rejected. Making every call `ask` would stall routine night work and overload morning reviewers, who may approve alerts without context. A remaining risk is false-negative data detection or misuse of an approved vendor/account.

## Part 3: Explain your own numbers

### Q1

Number: 5.5174
Why (at most 40 words): Higher reasoning can improve accuracy, but its token cost grows faster than correctness here; use the larger budget only when the gain justifies that extra cost.

### Q2

Number: 10175 tokens
Why (at most 40 words): In an agent run, descriptions and bodies included on every step consume context repeatedly, increasing input cost and crowding out useful history.

### Q3

Number: 1716
Why (at most 40 words): With γ=0, it values only the immediate reward and ignores future consequences; it may choose a quick gain that creates costly later failures.

### Q4

Number: -218000 KZT
Why (at most 40 words): Reward net verified value per invoice, adjusted for error and review costs. It can still game this by sending difficult cases to humans or exploiting weak audits.

### Q5

Number: 88200 entries
Why (at most 40 words): A function approximator shares patterns across states, reducing memory and helping with unseen combinations; it can generalize badly and assign unsafe values to rare cases.
