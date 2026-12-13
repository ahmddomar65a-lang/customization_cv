<!-- kb-06: URLS + TAILORING GUIDE. Two halves: (A) the CLOSED URL list,
(B) how to prioritize and the email template. Delete comments after filling. -->

# {{YOUR_NAME}} — Knowledge Base (Part 6): URLs & Tailoring Guide

## 7. All Real GitHub URLs (Use Exactly — Never Invent)

<!-- The CLOSED list. The agent may link NOTHING not listed here.
- Copy-paste each URL, open it, verify it resolves.
- Group: PROFILE urls (always allowed), project urls (linkable), and PRIVATE
repos (written WITHOUT links, never given to the agent as URLs at all).
- NEVER list private repo URLs here: the agent treats this page as "linkable
only"; private projects appear in kb-05 as name-only entries. -->

### Profile URLs (always allowed in outputs)

- LinkedIn: https://{{LINKEDIN_HANDLE}}
- GitHub profile: https://{{GITHUB_HANDLE}}
- Portfolio (optional, only if online): {{url_or_none}}

### Project URLs (linkable, verified public)

<!-- One line per project: name + URL. These pair with the kb-05 blocks. -->

- {{PROJECT_NAME}}: https://{{repo_url}}
- {{PROJECT_NAME_2}}: https://{{repo_url}}

### NO LINK list (private repos, written without links, never as URLs)

<!-- Name-only so the agent can mention them but never link them. -->

- {{PRIVATE_PROJECT_1}}: NO LINK (private)
- {{PRIVATE_PROJECT_2}}: NO LINK (private)

## 8. Tailoring Guide

### The base CV (no-JD mode)

<!-- Decide your own locked choices so the agent does not re-ask you:
- Default title line (exact): {{PRIMARY_IDENTITY_LINE from kb-01}}
- Summary: 3 sentences (who you are, what you solve, strongest real number).
- Skills: how many category lines, which must-include keywords (CI/CD? Git?).
- Projects: how many and which are the default 2-3 (see kb-05b).
- Length: 1-2 pages, never padded. -->

- Default title line (exact): {{PRIMARY_IDENTITY_LINE}}
- Default experience order: newest role first = {{name from kb-02/kb-03}}
- Default projects (2-3): {{see kb-05b default pick list}}
- Strongest real number for summaries: {{metric}}

### When to emphasize what

<!-- Small table: JD type => lead with. The agent reorders strengths. -->

| JD asks for | Lead the CV with (from kb-02/03/05 entries) |
|---|---|
| {{backend}} | {{entry name(s)}} |
| {{devops}} | {{entry name(s)}} |
| {{full-stack}} | {{entry name(s)}} |
| {{mobile}} | {{entry name(s)}} |

### Term glosses (first use in any CV)

<!-- Acronyms the agent must gloss on first use. Write your own:
Term => gloss it must receive. -->

- {{TERM}} => {{gloss}}
- {{Odoo-like term}} => {{gloss}}

### Job-application email + Gmail compose link mode

<!-- The agent builds this email when asked, from these fields: -->

- To: {{the email from the job post; if none, the agent MUST ask, never guess}}
- Subject default (only when the post gives none): Application – {{role}} – {{YOUR_NAME}}
- Subject rule (HARD): copy the post's subject VERBATIM when provided.
- Body: 3 short paragraphs + sign-off: (1) role fit + one real metric,
  (2) 2-3 kb-fact proof points, (3) availability + "CV attached".
- Output: a To/Subject/Body block + ready Gmail URL:
  `https://mail.google.com/mail/?view=cm&fs=1&to=<TO>&su=<SUBJECT>&body=<BODY>`
  URL-encoded (spaces %20, newlines %0A), ≤2000 chars. NEVER claim the link
  attaches the CV — attach the PDF yourself after Gmail opens.
