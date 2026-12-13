# CV Tailor Kit — how anyone can use it with any code agent

This kit is a **generic, reusable version** of the CV-tailoring workspace. It is
NOT tied to one person: you (the new person) fill in your own career facts, and
any AI code agent tailors ATS-ready CVs, cover letters, and job-application
emails (with a ready Gmail compose link) from your facts. Nothing is invented
by the agent: if a fact is not in your knowledge-base files, it does not exist.

## What is in this kit

```
kb-templates/          8 knowledge-base skeleton files (kb-01 .. kb-07) + a README.
                       YOU fill these with your own facts. This is the heart.
agent-instructions/    AGENT.md (the prompt that turns any code agent into your
                       CV tailor) + GitHub MCP setup snippets + per-agent install
                       guide + markdown-pdf.css (print styling for PDF export).
guides/                This README + two focused guides:
                       pdf-export.md     how MD → PDF works in VS Code
                       editing-vscode.md what a new person edits, and where
```

The sibling folders `claude/`, `grok/`, `opencode/` belong to the person who
built this kit. You can ignore them; they show what a *filled* kit looks like.

## The 8-step setup (once)

### Step 1 — Install any ONE code agent

The kit works with every agent that can (a) read files in a folder, (b) write
files, and (c) optionally connect to an MCP server. Any of these:

| Agent | Where | Notes |
|---|---|---|
| opencode | https://opencode.ai | terminal, any model, cheapest path |
| Claude Code | https://claude.com/claude-code | terminal |
| Cursor | https://cursor.com | VS Code-like editor |
| GitHub Copilot Chat | VS Code extension | instructions via `.github/copilot-instructions.md` |
| Gemini CLI | https://github.com/google-gemini/gemini-cli | instructions via `GEMINI.md` |

Do not know which? Pick opencode or Claude Code. All steps below are identical.

### Step 2 — Create your workspace

1. Make a fresh folder, e.g. `my-cv-kit/`.
2. Copy the 8 `kb-templates/kb-*.md` files into `my-cv-kit/kb/`.
3. Copy `agent-instructions/markdown-pdf.css` to the **root** of
   `my-cv-kit/` (must sit at the root, not inside `kb/`; see
   `pdf-export.md` for why).
4. Open the **folder** in VS Code or your terminal (`File > Open Folder`,
   NOT just one file). The agent also works from this folder.

Final layout:

```
my-cv-kit/
├── markdown-pdf.css        (workspace root, do not move)
├── kb/
│   ├── kb-01-identity-positioning.md
│   ├── kb-02-experience-main-job.md
│   ├── kb-03-experience-other.md
│   ├── kb-04-education-skills.md
│   ├── kb-05a-projects-production.md
│   ├── kb-05b-projects-personal.md
│   ├── kb-06-urls-tailoring-guide.md
│   └── kb-07-rules-fixed-lines.md
├── output/                 (created by the agent later)
└── (agent config files, see install-per-agent.md)
```

### Step 3 — Fill your knowledge base (the most important step)

Edit each `kb/kb-*.md` file and replace every `{{PLACEHOLDER}}` with your own
career facts. Two rules make the whole system work:

- **kb = the only truth.** The agent never invents skills, metrics, URLs, or
  jobs. If it is not in these files, the agent treats it as nonexistent.
- **Be honest, exact, and complete.** Real numbers only ("cut deploy time
  ~80%"), exact dates, exact stack per project. Weak CVs come from vague kb.

Field-by-field walkthrough per file: see `kb-templates/README.md`;
hands-on VS Code editing steps: see `guides/editing-vscode.md`.

### Step 4 — Connect the GitHub MCP (recommended, not required)

The GitHub MCP lets the agent look at your own GitHub repositories: list them,
read languages and READMEs, check which are public, and use that as evidence.
It powers the **REPO-SCAN mode** (next section): the agent recommends which job
positions you should target based on your repos + your kb files.

Setup (10 min): `agent-instructions/mcp-setup-snippets.md` has the exact
JSON config for opencode / Claude Code / Cursor / Copilot + the GitHub token
steps. If you skip it, everything else still works; REPO-SCAN falls back to
your kb files alone.

### Step 5 — Install the agent instructions

`agent-instructions/AGENT.md` is the prompt that turns an agent into your CV
tailor. Install it per your agent:

- **opencode**: `.opencode/command/cv.md` (slash command `/cv <JD>`) or the
  `instructions` entry in `opencode.json`
- **Claude Code**: `.claude/commands/cv.md` or include it from `CLAUDE.md`
- **Cursor**: `.cursor/rules/cv-tailor.mdc`
- **Copilot**: `.github/copilot-instructions.md`
- **Gemini CLI / Codex**: `GEMINI.md` / `AGENTS.md`

Exact contents per agent: `agent-instructions/install-per-agent.md`.
After installing any config file: **quit and restart the agent** (config is
not hot-reloaded in most agents).

### Step 6 — Verify on first run

Start a chat from the workspace and ask:

> Confirm you can read kb-01 through kb-07. Read kb-07 in full, then restate
> its rules in 5 short bullet points and tell me your output file path.

Correct answer proves the instructions and the kb are wired up. Wrong or
hallucinating answer: the chat is outside the workspace, or the instructions
were not installed (see Step 5), or the kb folder is missing a file.

### Step 7 — Use the four modes

Start a **fresh chat per job application** (one JD = one thread keeps the
context clean).

| Mode | You say | You get |
|---|---|---|
| **REPO-SCAN** | "Scan my GitHub repos and recommend what positions I should target" | Agent (via GitHub MCP) lists your repos, infers the stack of each from languages + READMEs, cross-checks them against your kb, and recommends 2-4 positions you genuinely qualify for, with which experience/projects should lead. Anything missing from the kb is proposed to you as a draft entry — it is NEVER added without your confirmation. |
| **JD mode** | paste the full job description | Tailored CV written to `output/{{YOUR_NAME}}.md` + Quick Assessment in chat (match %, strengths, named gaps) |
| **Generic mode** | "give me the base CV" (no JD) | All-purpose CV with you default title line; reusable everywhere (Wuzzuf, Gulf portals, LinkedIn) |
| **EMAIL mode** | "give me the application email / Gmail compose link" | To / Subject / Body + a ready Gmail compose URL (≤2000 chars). Subject copied VERBATIM if the post specifies one. The link cannot attach files: attach the CV PDF yourself after Gmail opens |

The agent always writes the CV to `output/{{YOUR_NAME}}.md` (overwrites, same
file) and reports only the path in chat — the .md is the deliverable.

### Step 8 — Export the PDF

VS Code needs once: the **Markdown PDF** extension
(`yzane.markdown-pdf`) + your `markdown-pdf.css` wired in workspace settings.
Then: right-click the .md → `markdown-pdf: Export (pdf)`.
Full walkthrough + the critical CSS-location rule + troubleshooting:
`guides/pdf-export.md`.

## Maintenance (keep it working)

- **kb-first:** every time you gain a skill, ship a project, or hit a real
  number, add it to the kb files and tell the agent "re-read the kb" or
  restart. The agent never remembers facts from old chats on purpose.
- **Instruction drift:** agents that embed instructions into their UI
  (Grok/Claude Projects, pasted prompts) silently keep the OLD text when the
  file changes. Whenever you update kb or rules: re-install/re-paste the
  instructions, then re-run the Step 6 verification prompt.
- **One thread per application** so each chat keeps exactly one JD in context.

## Quick reference — agent output contract

- reads `kb/` files before drafting; never invents
- chat shows only: Quick Assessment, self-check results, file paths, email link
- CV body goes ONLY to `output/{{YOUR_NAME}}.md`; cover letter to
  `output/{{YOUR_NAME}} - Cover Letter.md` when requested
- no em dash anywhere in output · no `###`/`####` in the CV · skills as
  bold-label comma lists, never a Markdown table · `<br>` on every line that
  must stay alone · dates inline · PDFs are never read (you make them from md)
