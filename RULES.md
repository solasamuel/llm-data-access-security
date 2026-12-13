# Rules: scope discipline

These are the rules I hold myself to for all security research in this repository. Unauthorised access is an offence under the UK Computer Misuse Act 1990 whatever the intent, and only written authorisation protects anyone. If a case is unclear, the answer is "don't" until it is clear.

## 1. The only four things I test

| # | Allowed | What makes it allowed | What does not count |
|---|---|---|---|
| i | Assets explicitly in scope of a programme I have joined | The programme's published scope and rules, as they read on the day I test | Out-of-scope subdomains, "similar" assets, a vendor's other products, third-party services the target calls, anything listed as excluded |
| ii | My own systems | I own or control them: my code, accounts, machines and cloud resources | Anyone else's system, even with a verbal OK |
| iii | Local copies of open-source software | Running on my own machine or cloud account, with my own data | The project's hosted demo, public instances run by others, SaaS built on that software |
| iv | Labs, CTFs and competitions | Built to be attacked, within their own rules | The infrastructure behind the lab, other players, the platform itself |

**No "quick look" at anything else.** Not a single request, not "just to see if it's vulnerable". If I notice a possible issue outside these four, I write it down and leave it alone.

## 2. Never, whatever a scope says

- My employer's systems, my employer's clients, or sectors I have agreed with my employer to exclude.
- Employer time, equipment, accounts, networks, data or confidential knowledge.
- Denial of service, load or stress testing, or anything likely to degrade a service. Tools are throttled to programme rate limits.
- Other people's accounts or data. I test only with my own test accounts.
- Social engineering, phishing or physical testing.
- Payloads that reach other real users: stored prompt injections in shared content, poisoning a shared RAG index or memory, or anything that triggers actions for someone else.
- Exfiltration to anywhere except an endpoint I control, and only with synthetic data.
- Keeping, sharing or using any real data I happen to see.
- Submitting unverified AI-generated report text. Every impact statement is written and checked by me.

## 3. Before every session

1. Which of i–iv is this? If none, stop.
2. For programme work: re-read today's scope page and rules, and save a dated capture.
3. Is the target excluded under section 2? Check.
4. Own accounts, machine and network only.
5. Tools throttled to the programme's limits.
6. Any programme-specific requirements (test-account flags, identifying headers) set.

## 4. Stop conditions

- **Real user or personal data reached:** stop at once, take only the minimum needed to show impact, report it, and say what I saw.
- **A request would leave scope** (redirects, third-party APIs, internal infrastructure): stop at the boundary.
- **The service slows or errors because of testing:** stop and wait.
- **Unsure whether something is in scope:** stop and ask the programme in writing.
- **Tired or rushing:** stop.

## 5. Evidence

For every programme I keep a dated capture of the scope page (on joining, whenever it changes, and before every submission), a per-session log of what was touched and which rule allowed it, and per-finding evidence that uses only my own or synthetic data. For my own systems and local open source, I record the version or commit tested.

## 6. Before submitting a report

- Reproduced at least 3 times out of 5.
- Today's scope capture saved.
- Impact shown with my own accounts or synthetic data only.
- Report written and checked by me.
- Accuracy over volume.

Disclosure follows [DISCLOSURE.md](DISCLOSURE.md).
