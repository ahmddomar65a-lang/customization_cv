<!-- kb-07: FIXED LINES + HARD RULES. The agent reads this FIRST, in full,
every session, and re-checks every output against it. Short, exact, unambiguous.
Delete comments after filling. Do not make this file long: rules, not prose. -->

# {{YOUR_NAME}} — Knowledge Base (Part 7): Fixed Lines & Hard Rules

## 9. Fixed Lines (Copy Exactly — Never Modify URLs)

<!-- Lines that appear VERBATIM in every CV. Every line that must stay alone
ends with <br> (the pdf converter merges consecutive Markdown lines). -->

### Header block (exact pattern)

```
# {{YOUR_NAME}}
**[title line; per mode rules]**<br>
{{CITY}} · {{EMAIL}} · {{PHONE}}<br>
[LinkedIn](https://{{LINKEDIN_HANDLE}}) · [GitHub](https://{{GITHUB_HANDLE}})
```

### Education block (from kb-04, exact, <br> endings)

```
**{{INSTITUTION_1}}** · *{{DEGREE_1}}* | {{YEARS}}<br>
{{GRADUATION_PROJECT_LINE}}<br>
**{{INSTITUTION_2}}** · *{{PROGRAM_2}}* | {{short_dates}} · {{project line if any}}
```

### Additional-information line (from kb-04)

```
{{languages, military status if applicable, interests — one line}}
```

## 10. What NOT to Do (hard bans — checked on EVERY output)

<!-- One ban per line. Based on YOUR real limits. Starter bans (keep + extend):
- never invent any skill, metric, date, URL, or employer
- never link anything absent from the kb-06 allowed list; private repos stay unlinked
- never claim "production/live/serving customers" for anything not marked
  production in kb-05
- never state concurrent/dual employment explicitly: it shows only through dates
- no seniority language if a junior; match tense to role status
- no client/employer names that kb-02/kb-03 mark confidential
- learning repos are never cited as production evidence
- no em dash "—" anywhere in output; no ###/#### inside the CV body; the
  Skills section is bold-label comma lists, never a Markdown table
Every line below is a ban the agent MUST re-check before sending. -->

- {{BAN_RULE_1}}
- {{BAN_RULE_2}}
- {{BAN_RULE_3}}

## 11. Self-check list (agent runs it before every send)

Agent verifies ALL before finishing:

- zero em dashes; no `###`/`####` in CV body
- skills: bold-label comma lists with `<br>`, never a table
- header/education/project-name lines end with `<br>`
- every URL is from kb-06; every claim is from the kb files
- dates real; tense matches role status; no seniority overstating
- confidentiality bans from kb-02/03/05 respected (no client names, no live
  claims on private work)
- CV written to `output/{{YOUR_NAME}}.md` file (never printed whole in chat);
  cover letter to `output/{{YOUR_NAME}} - Cover Letter.md` if requested
- email mode: subject verbatim when the post specifies one; Gmail compose URL
  encoded ≤2000 chars; never claim the link attaches files
- PDFs are never read and never claimed reviewed (the .md is the deliverable)
