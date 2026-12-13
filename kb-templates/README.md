# Knowledge-base templates — writing checklist

These 8 files are templates. Copy them into your workspace under `kb/`, then
replace every `{{PLACEHOLDER}}` with your own career facts. Your filled kb is
the ONLY source of truth for the CV agent: it never invents skills, metrics,
URLs, jobs, or links. Facts left out never appear. Be exact and honest.

## Global rules while filling

1. Fill ONE file at a time; save after each (`Ctrl+S`).
2. Remove every `{{...}}` pair; the agent treats leftover placeholders as missing data.
3. Where a section shows `<!-- DELETE-THIS-BLOCK-... -->`, that comment is a
   self-destructing instruction: delete the comment and its example after
   writing your own equivalent.
4. Real numbers only ("reduced onboarding time 70%", "20+ automated tests").
   One strong true number beats five adjectives.
5. Dates in `Month YYYY – Month YYYY` form. Use `–` (en dash) inside date
   ranges, never `—` (em dash) anywhere.
6. For every public repo URL: open the link and verify it resolves before
   writing. Private repos are written WITHOUT links, marked `NO LINK (private)`.
7. kb-07 is the agent's rule book: keep it even if it ends up short.

## Field-by-field per file

### kb-01-identity-positioning.md (who you are)
- contact: legal name, city, phone, email, LinkedIn handle, GitHub handle — exactly as they must appear on the CV header.
- primary identity: one line, e.g. "Backend engineer" — this is the CV's default title.
- background arc: 2-3 lines on how you got here (studies to current roles).
- target roles, by priority: the positions you actually apply for; the agent leads the CV with whichever you name.
- key differentiators: 3-6 bullets of rare, verifiable strengths (certains stacks production-grade, cross-domain experience).

### kb-02-experience-main-job.md (your most important role)
- One entry per employer: company, role title, location (Remote/On-site/City), dates, current-or-finished status.
- Bullets: action verb first, what you did + real outcome + (key technologies). The agent picks and trims; your kb must have MORE bullets than any CV needs (a full role = 8-12 bullets in kb).

### kb-03-experience-other.md (part-time, freelance, internships, older roles)
- Same format per entry; label part-time roles explicitly.
- Freelance roles: NEVER name the client in kb-03 if you would not name it in CVs; mark them "no client name, no links".

### kb-04-education-skills.md
- Education blocks: institution · degree · years · graduation project (+public link if exists).
- Skills: every technology you can honestly claim, grouped by category (Languages, Backend & APIs, Databases, DevOps & Cloud, AI, Storage & Messaging, etc.). Mark "working knowledge only" for weak claims so the agent never overstates them.

### kb-05a-projects-production.md + kb-05b-projects-personal.md
- One block per project: name, public URL or NO LINK, exact Stack line, 1-2 result bullets, whether it is production/personal/learning.
- Put your flagship/professional projects in 05a, personal and learning ones in 05b. Learning repos must be labeled so the agent never cites them as evidence.

### kb-06-urls-tailoring-guide.md
- The CLOSED list of every URL allowed in any output (GitHub profile, projects, LinkedIn). The agent may link nothing beyond this list.
- Tailoring guide: which strengths to lead with for which JD type (a small table), term glosses for acronyms (e.g. "Kubernetes (cloud container orchestration)"), and the email-template subject you default to.

### kb-07-rules-fixed-lines.md (hard rules)
- Fixed header/education block lines copied exactly (with `<br>` endings).
- What NOT to do in your case: things like "never name my client", "never claim this private project is live", "no seniority language". The agent re-checks every output against this list.
- One ban per line, short, unambiguous.

## Definition of "filled"

- No leftover `{{...}}`, no instruction comments left behind
- kb-02/03 every entry has: header line in the exact format, tense noted, bullet count
- kb-05 every project has: Stack line + bullet(s) + link status
- kb-06 URL list contains every URL you will ever allow
- First-run check passes (guides/README.md Step 6)
