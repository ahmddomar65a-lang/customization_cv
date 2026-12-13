# Install AGENT.md into your agent (per agent)

`agent-instructions/AGENT.md` contains the prompt between the
`---BEGIN-CONFIG---` and `---END-CONFIG---` markers. Below, INSTALL CONTENT
means only that text between the markers (replace both `{{FULL_NAME}}`
occurrences inside it with your name — nothing else is edited).

After installing or changing anything: **quit and restart the agent**;
most agents do not hot-reload config.

## opencode (any folder — repo: opencode.ai)

Pick ONE (A is the most reliable for weak models):

- **A. Slash command (recommended).** Create `.opencode/command/cv.md`:

  ```
  ---
  description: Tailor CV / cover letter / application email from the kb against a JD; /cv alone = base CV.
  ---
  [INSTALL CONTENT here, then:]
  $ARGUMENTS holds the Job Description text when provided.
  ```

  Run: `/cv <full JD>` or `/cv` for the base CV, `/cv email mode: <JD>` for a mail.

- **B. Config instructions.** In `opencode.json`:

  ```json
  { "instructions": ["AGENT.md-installed-path", "other-instructions-you-have"] }

  ```

  (point the entry at wherever you place the INSTALL CONTENT as a file).

- **C. Agent file.** `.opencode/agent/cv.md` with frontmatter
  `description: Tailors CVs from the kb; use for CV requests.` and the
  INSTALL CONTENT as body; switch agents before working.

- **D. Paste per chat** (no config): first message of a chat = INSTALL CONTENT
  exactly.

## Claude Code (Anthropic)

- **Slash command.** Create `.claude/commands/cv.md` with the INSTALL CONTENT
  and the line `$ARGUMENTS` at the bottom. Run `/cv <JD>`.
- Or append the INSTALL CONTENT to `CLAUDE.md` (project) — applies to every chat.

## Cursor

Create `.cursor/rules/cv-tailor.mdc`:

```
---
description: CV tailoring from kb; apply when the user asks for CV/cover letter/job email
globs:
alwaysApply: false
---
[INSTALL CONTENT]
```

## GitHub Copilot (VS Code)

Create `.github/copilot-instructions.md` with the INSTALL CONTENT.
Copilot Chat loads workspace instructions automatically (check the
`github.copilot.chat.codeGeneration.instructions`/workspace prompt settings
are default-on). Run requests as plain chat text; keep `/cv`-style
shortcuts out — Copilot does not need them.

## Gemini CLI

Create `GEMINI.md` at the workspace root with the INSTALL CONTENT
(loaded every session).

## Codex CLI / other agents

- Codex: `AGENTS.md` at the root, INSTALL CONTENT inside.
- Any terminal agent: whatever instructions/memories/project-context file it
  documents (frequently `AGENTS.md` — search your agent's docs for
  "project instructions").

## Web/Project agents (Grok, Claude.ai, etc.) — the paste trap

Instructions pasted into a Project's instructions field NEVER sync from disk:
after any kb or rules change, re-paste the INSTALL CONTENT manually and re-run
the verification below. Facts (kb files) get uploaded to Project Sources; big
files stay local — upload only what the platform accepts.

## Verify after any install

New chat inside the workspace folder:

> Confirm you can read kb/kb-01..kb-07. Read kb-07 in full, restate its rules
> in 5 bullets, name your output file path, and confirm whether the GitHub MCP
> tools are available.

Expected: correct rules restated (not paraphrased loosely), path =
`output/{{FULL_NAME}}.md`, MCP availability honestly reported. Anything vague:
config not active — re-check this guide's file location for YOUR agent
and restart it.
