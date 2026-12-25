# 12 reflected XSS from one reflection point

| | |
|---|---|
| Type | Reflected XSS |
| Program | A public VDP on HackerOne; the name is not published |
| Target | target.com (a placeholder; the real domain is not published) |
| Status | 12 reports, all duplicates |

## Summary

After a stretch of studying and solving labs, I decided to start hunting on real applications. I opened HackerOne, picked a public VDP and started.

The small observation it started from: most of the subdomains I found looked almost the same, and the differences were in the published content and the pages. One reflection point in one path turned into 12 bugs on 12 subdomains.

## Recon

```
subfinder -d target.com -all -recursive
```

The tool collected the subdomains, and then I opened them by hand and looked at the differences.

## First attempt: the search parameter

I started by injecting test input into the search parameter. The input was reflected in the page, which looked promising. But after a few tries it turned out the app handled the input properly, and I could not get JavaScript to run through that parameter.

## Second attempt: the URL path

Instead of focusing only on normal parameters, I tested the URL path itself. I put input in the path and found it reflected.

## Analysing the reflection

I opened the source code to see how the input was reflected and understood the context. After that, the payload was:

```
'),confirm('1337
```

I put it in the URL path and opened the link, and the JavaScript ran.

![The confirm dialog firing from the payload in the URL path](xss-alert.png)

## From one bug to 12

I went back to the rest of the subdomains and tried the same path with the same payload. The payload worked on all of them: the same issue on 12 different subdomains.

## Result

I submitted 12 reports. All of them were marked as duplicates, which was not a surprise, since the subdomains share the same setup and the same bug. The program confirmed the issues had already been reported and fixed.

None of the 12 became a unique accepted finding, but the experience was the first real step in my hunting.

## Lesson

One reflection point can be more than one finding when the infrastructure is shared. And that takes you back to something bigger: the observation you make during recon, like noticing the subdomains look the same, is what sets the size of the finding before you even start.

---

An earlier version of this write-up was published on Medium: [How I Discovered 12 Reflected XSS Vulnerabilities Across Multiple Subdomains](https://z-cypher1337.medium.com/how-i-discovered-12-reflected-xss-vulnerabilities-across-12-subdomains-2e6b7bc51004)
