# writeups

Three HackerOne findings written up the way the report went: the request, the proof, the decision that came back.

These are not write-ups of what a bug class is. Each file is one finding of mine, start to finish, including the part where I was wrong and the part where the report was closed. Every target is unnamed and every payload is either defanged or shown as the shape that worked.

**Who it is for.** Someone learning to hunt who wants to see how a finding is actually proved and written, and anyone triaging reports who wants the hunter's side of the queue.

## The three

| # | File | What it is | Status |
|---|---|---|---|
| 01 | [From self-XSS to CSRF](walkthroughs/01-self-xss-to-csrf.md) | Reflected XSS that a missing CSRF token turns into an issue worth reporting | Triaged, 4.7 Medium |
| 02 | [First SQLi](walkthroughs/02-first-sqli.md) | Time-based blind SQL injection in a login form | Accepted, rated Critical, resolved |
| 03 | [12 Reflected XSS](walkthroughs/03-12-reflected-xss.md) | One bug class across 12 subdomains | 12 reports, all duplicates |
| 04 | [The Database Dump That Wasn't a Dump](walkthroughs/04-schema-dump-in-the-web-root.md) | A web-root schema dump mapped credential and OAuth-token fields, with no records exposed | Resolved, rated High |

## What each one is worth reading for

- **01** is the smallest complete finding: how a self-XSS that nobody rates becomes real when the request that triggers it has no anti-CSRF protection, and where the chain has to break to be believable.
- **02** is the proof discipline. The subdomains everyone filters out as dead were the ones that paid, and the timing evidence had to be captured so it survived triage without an argument.
- **03** is method across a wide surface: how the subdomains were found, how 12 separate reports were written off one finding, and why they all came back as duplicates.

Read 01 first if you have not reported anything yet. Read 02 for how a Critical is proved. Read 03 for what to do when the estate is the same app 12 times.

## The screenshots

The images in `walkthroughs/` come from my own reports: the Repeater delay, the databases sqlmap returned, the resolved report with its severity, and the alert box firing from the URL path. Program name, report ID and asset are blacked out in all of them.

## On Medium

- [Dead on Arrival: my first SQL injection was hiding in the subdomains everyone filters out](https://z-cypher1337.medium.com/dead-on-arrival-my-first-sql-injection-was-hiding-in-the-subdomains-everyone-filters-out-8a3f63c08580)
- [How I Discovered 12 Reflected XSS Vulnerabilities Across Multiple Subdomains](https://z-cypher1337.medium.com/how-i-discovered-12-reflected-xss-vulnerabilities-across-12-subdomains-2e6b7bc51004)

## Method, not just findings

The hunt these came out of is written down in [bug-bounty](https://github.com/Z-Cypher/bug-bounty): recon, 24 bug classes, proving impact, reporting. The client-side version is [pentest](https://github.com/Z-Cypher/pentest).

## Licence

MIT. Take the method, quote it, teach from it; keep the copyright line. See [LICENSE](LICENSE).

Last updated: December 2026
