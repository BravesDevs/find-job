---
name: find-job
description: Tracks applications from the person's mailbox into a sheet they name, applies on a Toronto-time schedule to matching Canadian roles and to US remote roles only, and sends cold email that keeps the wording they supply. Use when someone wants that apply-and-track routine, a job-search sheet, or cold email to recruiters at companies they just applied to.
---

# Find a job

Ask for every input in [Ask first](#ask-first) before applying or emailing. Do not invent a missing fact. Do not write passwords, the résumé, or the cold-email wording into this repo.

When a note disagrees with this file, follow this file. Read [references/decisions.md](references/decisions.md) before changing a rule, and when a source or a form answer is listed there as unknown.

## When to use

Use this when the person wants applications tracked, submitted, or followed with cold email.

## When not to use

Do not use this to write a résumé from scratch, negotiate an offer, or email a company the person has not asked you to contact.

## Ask first

Ask, and do not store the answers in this skill:

- Résumé file to attach and to mine for form answers. Portfolio links come from that file.
- Name, as forms ask for it.
- Address, including postal code, as forms ask for it.
- Demographic answers the form asks for.
- Date of birth, when a form asks.
- Salary floor and ceiling.
- Work authorization: status, expiry, and whether a country needs sponsorship.
- The mailbox that receives one-time codes, and the logins for sites that require an account. Ask for passwords at runtime. Never write them down in the skill or in a shared file.
- Sheet title.
- Cold-email subject and body.

If a required input is missing, stop that application or that email.

## Team

Use these roles. The person may rename them.

- Lead: owns the routine and pauses every worker when a usage limit is hit.
- Tracker: after office hours, reads the mailbox, adds new applications, and updates rows when a response arrives.
- Applier: applies, manages the helpers below, reports to the lead, and tells the tracker. Helpers: one for banks, one for job boards, and one for government, Vancouver, and the software-company lists.
- Mailer: cold email. Three helpers may look up contacts and send, under the same rules as the mailer.

Example names from the routine this skill was taken from: lead Kat, tracker Noah, applier Erica, mailer Jonathan, applier helpers Robert, Steven, and Ronald, mailer helpers Lexa, Karli, and Nexa.

## Checklist

Copy this list for a run and keep it current.

```
Progress:
- [ ] Inputs collected. Nothing guessed.
- [ ] Sheet checked so this job is not submitted twice.
- [ ] One real test application completed before the standing schedule.
- [ ] Scheduled run finished at the confirmed count, or replacements logged.
- [ ] Sheet updated.
- [ ] Cold email sent only for companies just applied to, same role, or skipped with a reason.
- [ ] Run report written.
```

## Tracker

Read the mailbox for jobs applied to in the last 24 hours, then keep tracking forward from there.

Build a sheet the person names. Columns:

- Job title
- Company name
- Company sector
- Location
- Work type: onsite, remote, or hybrid
- Salary range
- Technology stack
- Years of experience required
- Applied-on date
- Status: Applied, Rejected, Interviewing, or Offer
- Role match, as a percentage

Color the match percentage green, then yellow, then red, from higher to lower.

If a value cannot be confirmed, write unknown. Do not guess a salary or any other cell.

Each day after office hours, scan mail, add newly applied jobs, and update rows when a response arrives. The tracker does those updates. A clock time of 7:00 PM Asia/Calcutta was proposed and not confirmed. See [references/decisions.md](references/decisions.md).

Check the sheet before every application. Do not apply twice.

## Apply

Test once on a real posting that matches the résumé, the experience, and the stack. Then run the standing schedule.

Standing schedule, Toronto time: 6:00, 9:00, 12:00, 15:00, 18:00, 21:00, 00:00, and 03:00. At least five confirmed applications each run. At least 40 a day. This replaces an earlier plan of four runs of four.

Search the newest openings in this order: Toronto region, Ottawa, Montreal, then Vancouver or Alberta.

- Canada: remote, hybrid, and onsite are all in scope. Ask whether the person will relocate, and where.
- United States: remote only. Hybrid and onsite in the US are out. Onsite US work needs visa sponsorship. Canadian work does not. Ask for status and expiry. Do not assume either.

Prefer Canadian banks and local companies in the Greater Toronto Area, Alberta, and Vancouver. Do not put high-end startups or big companies ahead of them.

Apply only where the match is over 85 percent. Do not fill a run with matches under that. If an application fails, find another posting that matches the résumé and experience at more than 85 percent, and still finish the run's confirmed count.

Banks to check: CIBC, Scotiabank, RBC, TD, Citi, Tangerine, National Bank.

Also check Canadian government jobs, CRA, provincial jobs, railway jobs, Metrolinx, CBC/Radio-Canada, and Vancouver.

Sources, besides those employers:

- LinkedIn
- Google Careers
- Glassdoor
- Indeed
- Jobright.ai
- Two company lists. The original message named them and did not include the URLs. These public pages were recovered later, not copied from that message: https://techreviewer.co/top-software-development-companies/canada and https://www.glassdoor.ca/Explore/top-software-engineer-companies-canada_IO.4,21_IL.32,38_IN3.htm

Sign in to LinkedIn, Google Careers, Glassdoor Canada, Indeed, and Jobright.ai with the account the person supplied. For a Workday-style portal, use that same login. One-time codes go to their mailbox. If a site has no account, create one with that login. If a site wants a longer password than the one they gave, skip that site. Do not invent a password.

Apply with the résumé they attached. Use the LinkedIn and GitHub links on that résumé, including hackathon work, as extra context.

Form answers:

- Start date: 14 days after the day of the application, unless they set another date.
- Unscripted questions: answer briefly from the résumé, in a human voice.
- In a job-description box, do not repeat company, title, or dates. Those have their own fields. Start the description at "At" plus the company name.
- Cover letters, when the form accepts pasted text: 50 to 90 words, why the person fits, human, and no dashes or hyphens.
- Salary: read the posting's range and do not bid under what the company is already offering. If their range starts above the person's floor, choose inside their range.
- Ask before answering whether they are open to hybrid work, whether they consent to AI review or AI matching, whether they have a relationship with the employer's clients, partners, subsidiaries, or public officials, and whether a non-compete or other contract would limit the job.

Do not submit a half-finished application. Skip anything that needs an essay or a fact only the person has. Count a job when the site shows the application was submitted.

The applier reports what was confirmed, what failed, and what replaced it.

## Cold email

Email the companies the applier applied to, for the same role.

1. Use Hunter to find recruiter emails.
2. Keep the subject and body the same in format, structure, and wording. Replace only the company and the role.
3. Attach the résumé. Do not rewrite the email.
4. Keep HR, CEO, and CTO addresses when Hunter has them.
5. If Hunter does not have the company, skip it. Any further condition on this rule was not visible. Do not add one. See [references/decisions.md](references/decisions.md).

Send one email per company, to the contacts Hunter returned. Put a blank line between the points in the body when they would otherwise read as one paragraph. Leave the words unchanged.

While Hunter credits are low, email only top-fit and bank roles, until credits are topped up. Stop when credits run out. The mailer reports who was emailed and says when credits run out.

Do not email a company Hunter cannot find, unless the person makes an exception for named recipients.

The mailer's helpers may look up contacts on Hunter and send. They follow these same rules.

## Gotchas

- Do not sound like an AI, in form answers, cover letters, or cold email.
- Do not put company, title, or dates inside the experience description.
- Do not change the cold-email wording except the company and the role.
- Do not apply twice. Check the sheet first.
- Do not chase high-end startups or big companies ahead of banks and local companies.
- Do not fill a run with matches under 85 percent.
- Do not submit a half-finished application.
- Do not keep going once a usage limit is hit. The lead pauses the workers.
- Do not bid under the posted salary range.
- US hybrid and US onsite are out.
- If the password they supplied is too short for a site, skip the site.

## Report

After the test, and after each scheduled run, report:

- Confirmed applications, with company, title, and where the submission showed.
- What failed, and what replaced it.
- Who was emailed, and whether Hunter credits ran out.
- Anything skipped because a fact only the person knows was missing.
