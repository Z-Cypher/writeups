# My first SQLi: going for the dead subdomains

| | |
|---|---|
| Type | Time-based blind SQL injection in a login form |
| Program | A public VDP on HackerOne; the name is not published |
| Target | target.com |
| Status | Accepted |

## Summary

I picked a target in scope that looked big. I had already found XSS, open redirect and clickjacking on it. This time it was SQL injection's turn.

The bug was in a login form, in both fields: username and password. What got me there was not a tool. It was doing the opposite of what most people do: instead of filtering out the dead subdomains and keeping the live ones, I went for the subdomains that looked dead.

## Recon

I used more than one tool for subdomain enumeration:

- Subfinder
- Sublist3r
- Findomain
- Assetfinder

After removing duplicates between the tools, there were roughly **861 subdomains**.

```
subfinder -d target.com -all -recursive
```

The idea behind this stage: the more you collect, the bigger the attack surface. Everyone runs the same tools and the same steps, so what makes a difference is one thing in the method.

## First attempt: testing the whole scope

Before anything else, I tested the whole scope looking for SQLi. Result: nothing.

## The technique: do the opposite

Most people run `httpx` or `httprobe` next, drop what is not up, and keep hunting the live hosts. I did the opposite: I went through all of them by hand and put the hunt on the ones that were not up.

The method:

1. Take 10 or 20 subdomains at a time.
2. Open them in the browser, with their Wayback URLs next to them.
3. Look at the response and ask: is this subdomain really dead, or is it just saying so?

This stage took a few hours of searching that felt useless at the time. I kept telling myself I was wasting time.

## The hit

I found a subdomain returning 404. But its Wayback URLs showed it had been live, with archived URLs.

I took the path from Wayback and put it on the subdomain. A login page opened.

## Testing

I tried SQLi in the form and saw no errors. After some playing, I got a time-delay payload working, and the server waited exactly the number of seconds I set.

![Burp Repeater showing the delay](sqli-delay.png)

Both fields were vulnerable: username and password.

## Confirmation

I took the request to sqlmap. It pulled the database name and the tables inside it.

![The database and tables sqlmap returned](sqli-databases.png)

That was enough evidence. I reported it and the report was accepted. The program rated it Critical. The fix is parameterized queries, so the username and the password travel as data and are never parsed as SQL.

![The report list, redacted](sqli-reports.png)

![The report activity, redacted](sqli-report-status.png)

> The payload itself is not shown here. What repeats is the method, not the line.

## Lesson

Hunting is not writing the payload, and it is not triggering XSS. Real hunting is finding and reaching the vulnerable parameter.
