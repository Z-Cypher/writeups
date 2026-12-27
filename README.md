# writeups

Four write-ups from my HackerOne reports, written the way the report went: the request, the proof, the decision that came back. Three are one report each. The fourth is 12 reports of one bug class on 12 subdomains, all closed as duplicates.

These are not write-ups of what a bug class is. Each file follows one of my reports from start to finish - in 03, one bug class across 12 reports - including the part where I was wrong and the part where the report was closed. Every target is unnamed and every payload is either defanged or shown as the shape that worked.

**Who it is for.** Someone learning to hunt who wants to see how a finding is actually proved and written, and anyone triaging reports who wants the hunter's side of the queue.

## The four

| # | File | What it is | Status |
|---|---|---|---|
| 01 | [From self-XSS to CSRF](walkthroughs/01-self-xss-to-csrf.md) | Reflected XSS that a missing CSRF token turns into an issue worth reporting | Triaged, 4.7 Medium |
| 02 | [First SQLi](walkthroughs/02-first-sqli.md) | Time-based blind SQL injection in a login form | Resolved, rated Critical (9.3) |
| 03 | [12 Reflected XSS](walkthroughs/03-12-reflected-xss.md) | One bug class across 12 subdomains | 12 reports, all duplicates |
| 04 | [The Database Dump That Wasn't a Dump](walkthroughs/04-schema-dump-in-the-web-root.md) | A web-root schema dump mapped credential and OAuth-token fields, with no records exposed | Resolved, rated High |

## What each one is worth reading for

- **01** is the smallest complete finding: how a self-XSS that nobody rates becomes real when the request that triggers it has no anti-CSRF protection, and where the chain has to break to be believable.
- **02** is the proof discipline. The subdomains everyone filters out as dead were the ones that paid, and a delay had to be turned into evidence a triager could act on.
- **03** is method across a wide surface: how the subdomains were found, how 12 separate reports were written off one finding, and why they all came back as duplicates.
- **04** is the one about writing. A schema dump with no rows in it was rated High, while the four-line README next to it, with the database password in it, was rated nothing at all, and the file says why.

Read 01 first if you have not reported anything yet. Read 02 for how a Critical is proved. Read 03 for what to do when the estate is the same app 12 times. Read 04 for how to write up a finding whose value is not visible in the file itself.

## The screenshots

The images in `walkthroughs/` come from my own reports: the Repeater request that carried the delay payload, sqlmap's database list, the resolved report with its severity, and the confirm box firing from the URL path. Program name, report ID and asset are blacked out wherever they appear.

## On Medium

- [The Database Dump That Wasn't a Dump](https://z-cypher1337.medium.com/the-database-dump-that-wasnt-a-dump-8be0502c39ea)
- [My First SQL Injection Was Hiding in the Subdomains Everyone Filters Out](https://z-cypher1337.medium.com/dead-on-arrival-my-first-sql-injection-was-hiding-in-the-subdomains-everyone-filters-out-8a3f63c08580)
- [How I Discovered 12 Reflected XSS Vulnerabilities Across 12 Subdomains](https://z-cypher1337.medium.com/how-i-discovered-12-reflected-xss-vulnerabilities-across-12-subdomains-2e6b7bc51004)

## Method, not just findings

The hunt these came out of is written down in [bug-bounty](https://github.com/Z-Cypher/bug-bounty): recon, 24 bug classes, proving impact, reporting. The client-engagement version is [pentest](https://github.com/Z-Cypher/pentest).

## Licence

MIT. Take the method, quote it, teach from it; keep the copyright line. See [LICENSE](LICENSE).

Last updated: December 2026
