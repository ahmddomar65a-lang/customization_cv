# Grok Project Setup — how grok.com Projects work and how to wire this KB

Sourced from grok.com/product behavior + xAI FAQ and third-party guides (METAGROK,
TipsMake, GoodDay), checked Oct 2026. Companion to `grok-web-project-instructions.md`
in this directory. The Claude equivalent is `../claude/claude-web-project-instructions.md`.

## What a Grok Project actually is

- A Project is a **workspace with three things bound together**: its own
  **instructions**, its own **uploaded files (Sources)**, and its own **chats**.
- The instructions field behaves like a **system prompt**: every chat started
  inside the Project layers them on top of Grok's default personality.
- Uploaded files become **persistent context**. They are NOT re-injected whole
  every message — Grok pulls relevant chunks **on demand (retrieval)**, the same
  partial-retrieval behavior that forces this KB to stay split into kb-01..kb-07.
- A **new thread inside the Project starts with instructions + file access** but no
  prior chat history. Threads opened from the **global chat list do NOT see**
  Project files or instructions.
- **Account-level Grok memory is a separate control** — it does not replace
  Project instructions, and Project instructions do not replace memory.
- Host matters: stay on **grok.com**; some hosts (e.g. `grok.x.ai`) and non-Chromium
  browsers can miss the Projects feature entirely (xAI FAQ recommends Chrome/Chromium).
- Editing instructions applies to **future responses** in the Project; old replies
  keep what they had. File caps per upload still apply (size/type checks like normal
  chat uploads).

## Setup steps (once)

1. Sign in at **grok.com** in Chrome/Chromium.
2. Open **Projects** in the sidebar (or `grok.com/project`).
3. **Create project**, name it e.g. `CV Tailor - Ahmed Omar`.
4. Paste the ENTIRE contents of **`grok-web-project-instructions.md`** into the
   **Instructions** field. Instructions only — never into a chat message.
5. Mode: leave **Auto** (or pin the strongest reasoning model available; rewrites
   and self-audits benefit from higher reasoning effort).
6. On the **Sources / Project Files** screen, upload all 8 kb files:
   `kb-01-identity-positioning.md`, `kb-02-experience-telnova.md`,
   `kb-03-experience-other.md`, `kb-04-education-skills.md`,
   `kb-05a-projects-production.md`, `kb-05b-projects-personal.md`,
   `kb-06-urls-tailoring-guide.md`, `kb-07-rules-fixed-lines.md`.
   Do NOT upload the big `Base.md` (local-only) or PDFs.
7. Create the Project, then **start chats from inside it** (New Conversation from
   the Project page — not from the global chat list).

## Verify on first run

Ask inside the Project: *"Confirm you have access to kb-01 through kb-07. Then read
kb-07-rules-fixed-lines.md in full and restate rule-by-rule in 5 lines."*
- Correct answer proves retrieval works and the instructions bound the thread.
- If files are missing: wrong host, wrong account, or the chat was opened outside
  the Project — the three usual causes of "instructions/files ignored".

## Operating rules the instructions file enforces (why it is shaped this way)

- **Retrieval-first**: instructions explicitly order Grok to retrieve kb-07 full +
  the relevant experience file before drafting, because chunks load on demand.
- **kb-only truth**: Grok has live web/X search on by default; the instructions
  override it so search results can never outvote the knowledge base.
- **Self-audit pass**: Grok 4.7 verifies its own work when asked — the instructions
  require an honesty pass against the retrieved kb chunks plus the SELF-CHECK list
  before any draft is returned.
- **No memory reliance**: facts about Ahmed come from kb files each session, never
  from account memory or earlier chats.

## Maintenance / drift protection

- This directory is a **sibling of `../claude/` and `../opencode/`** sharing the
  same kb-01..kb-07 files (keeps all three platform KBs identical).
  After any local update to the KB or the base CV content:
  1. Re-copy the changed kb-*.md files into all three dirs (grok/, claude/,
     opencode/) plus `.opencode/skill/cv-tailor/kb/`.
  2. Regenerate/re-paste `grok-web-project-instructions.md` into the Project
     Instructions field (the field does NOT sync from disk — it silently drifts,
     confirmed once on 2026-08-05 in the Claude copy: stale Skills-table rule
     produced wrong output for ~2 weeks).
  3. Re-run the first-run verification above.
- Keep chats per job application as separate threads inside the Project so each
  keeps one JD context (Grok holds long context well, but a fresh thread per JD
  keeps retrieval focused).
