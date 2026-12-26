# The Database Dump That Wasn't a Dump

*It held no rows. No customers, no emails, no password hashes, not one record. It was rated High anyway, and the file sitting next to it, the one that actually contained the database password, was rated nothing at all.*

| | |
|---|---|
| Type | Information disclosure, schema dump left in the web root |
| Program | A managed program on HackerOne; the name is not published |
| Target | booking.example |
| Reported | 2 March 2025 |
| Severity | High |
| Status | Resolved |

## The alert

I do not browse targets. I watch them.

Notify runs against the domains I am allowed to look at, and it tells me when a host that did not exist yesterday exists today. That is the whole trick, and it is not a clever one. New subdomains appear constantly: a marketing team spins up a landing page, a vendor stands up a staging host, an acquisition drags its old infrastructure along. Most of them are boring. Some of them are the newest, least-watched thing on the whole program, and they are up before anyone has had a chance to harden them.


One of those alerts landed, I opened the host, and there was a booking application on it. A login form, a booking flow, the ordinary shape of a scheduling product.

## What a web root leaves behind

I did not start with the application. I started with the directory it was deployed into.

Every framework leaves something behind. Configuration, migrations, changelogs, package manifests, seed data. In development those files are useful. On a public host they are a copy of the system's insides, sitting at a URL anyone can guess.

So I asked the web root a short list of boring questions.

```
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' https://booking.example/README.txt
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' https://booking.example/assets/sql/structure.sql
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' https://booking.example/composer.json
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' https://booking.example/.env
```

The README answered first. I will come back to it, because it is the more interesting story and it is not the one this piece is about.

The other one answered later: `/assets/sql/structure.sql`, 5.35 KiB, and the server handed it over without asking who I was.


## A file that is not data

A schema dump is not a leak in the sense people mean. Nobody's personal information is in it. If it appeared on a news site, the headline would be "nothing was taken".

So it is worth being precise about what it is: it is a map of everything the application knows, written in the exact vocabulary the application uses to ask for it.

The file defined ten tables. Appointments. Migrations. Roles. Secretary-to-provider links. Service-to-provider links. Services, with a price and a currency column. Service categories. A settings table. Users. And one table called `user_settings`, which is where the interesting part was.

```
CREATE TABLE IF NOT EXISTS `user_settings` (
    `id_users` INT(11) NOT NULL,
    `username` VARCHAR(256),
    `password` VARCHAR(512),
    `salt` VARCHAR(512),
    `working_plan` TEXT,
    `notifications` TINYINT(4) DEFAULT '0',
    `google_sync` TINYINT(4) DEFAULT '0',
    `google_token` TEXT,
    `google_calendar` VARCHAR(128),
    ...
)
```

(Table prefix removed.)

Read the columns in order. There is the username. There is the password, at 512 characters. A 512-character column is not where anyone keeps a plaintext password; that width is what a password hash looks like when the schema was written to survive a change of algorithm. There is the salt, next to it. That pair is the answer to the question every attacker asks after a dump: can I crack these, and how long will it take.

And then there is `google_token`.

That column is the one most people skim past. It is an OAuth token, stored because the application syncs appointments into a calendar. A token column in a schema means the application holds a credential that is not a password and is not rotated when one is, and that it grants access to a system outside the application entirely. The schema does not contain the token. It tells you the token exists, what it is called, and that it lives in the same row as the account.

That is the difference between reading a file and reading a map.

## Why a map beats a guess

The impact line I wrote at the time said the file could help an attacker inject SQL queries. That was true and it was undersold, because it makes the schema sound like a hint.

It is not a hint. It is the difference between a blind injection and a written one.

When you find an injection point and you do not know the schema, you guess. You test `1' AND 1=1--` and watch for a difference, you try to make the database talk, you pull table names one character at a time out of `information_schema`, and every step is a request the target can log, rate-limit or block. When you already have the schema, you skip all of it. You know the table is `user_settings`, you know the column is `password`, you know it is 512 characters, you know `id_users` joins to `users.id` because the foreign keys are printed at the bottom of the file. You write the query once.

That is what reconnaissance is worth: not information, time. The schema hands an attacker the one thing a defender's monitoring is worst at detecting, which is a small number of correct requests instead of a large number of wrong ones.

And the settings table made it worse in a quieter way. It was a key-value store: a `name` column and a `value` column of type LONGTEXT. Which means the application's entire configuration lives in one table, in rows, and the names of those rows are a list of every control the application has and can be told to switch off. You cannot read the values from a schema. You can read the list of switches.

## The rating I did not expect

Here is the part I did not expect, and it took me a while to understand it.

Two files, same host, five weeks apart.

The first was `/README.txt`, and it contained four lines: the database host, the database name, the database user, and the database password. That is not a map. That is the key. I reported it, the program took the page down, and the report closed with **no severity rating at all**.

The second was this schema file, with no credentials anywhere in it. It was rated **High**.

I have thought about that inversion more than I have thought about either finding, and I think the explanation is uncomfortable and useful.

A schema dump is legible. A triager opens it, sees table definitions, and the chain of consequences is one step long: this is the structure of their data, an attacker who can read it can write a better query, that is a real finding. It looks like a finding.

A README with four lines looks like debris. It is four lines. It does not look like anything, and the step from "four lines in a text file" to "someone logs into the production database" is not visible in the file. You have to carry it there yourself, in the impact section, in one sentence that a person skimming a queue will actually read.

The lesson is not that one rating was wrong. The lesson is that **severity is assigned to the thing a reader can see, not to the thing that is worth the most.** If the most valuable finding on a target is also the least dramatic-looking, and you write it up like the least dramatic-looking thing, it will be scored like one.

I know which of those two files I would rather have found as an attacker. It is not the schema.

## The fix

The fix is a deployment rule, not a code change. The web root should contain the files the application serves and nothing else. Migrations and schema dumps belong in the repository or in the pipeline, never in a directory the web server will hand out.

Two things that do not work, and they are the first two things people reach for: renaming the file, and adding it to `robots.txt`. Both leave it readable. A fuzzer finds a renamed file with the next wordlist, and `robots.txt` is a list of paths worth trying.

And if the schema was public, treat the column names as known. That is not a reason to rotate every password, but it is a reason to check whether the application has an injection point anywhere, because the cost of exploiting one just went down.

## The method, in order

1. Watch the domain's subdomains instead of browsing them. A new host is the least-hardened host on the program.
2. When one appears, walk its web root before you walk its features. The application was probably tested. The directory it was deployed into was not.
3. Ask for the deployment set by name: `README`, `.env`, `composer.json`, `composer.lock`, `CHANGELOG`, and anything under `sql/`, `db/`, `migrations/`, `backup/`.
4. When a `.sql` answers, read it for three things: which columns hold credentials, which columns hold tokens, and whether there is a key-value settings table that lists the application's own controls.
5. In the report, write what the schema *enables*, not that the file exists. "The column names and foreign keys remove the guessing from any injection on this host" is a sentence a triager can rate. "Sensitive file exposed" is not.
6. If the file that looks least dramatic is the one that actually gets you in, spend your impact paragraph there.

## What I learned

Two things.

The first is that the interesting file is rarely the loud one. `/assets/sql/structure.sql` is a name nobody gets excited about, and it was worth more than the four lines in the README that everybody would call the real bug, because it converted every future guess on that host into a single correct request.

The second is about writing. I described a map as a hint and it was rated as a hint. The file that needed no explanation was rated on its own merits. That is not a complaint about triage; it is a description of how reading works, and it applies to every report I write. If the value of a finding is not visible on the surface of the finding, then the surface is my job.
