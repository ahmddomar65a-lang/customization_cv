# Editing in VS Code — what a new person edits, and where

You will spend ~1 hour of VS Code work, mostly at setup, then almost nothing.
This guide walks you file by file. No coding background needed.

## 0. Two VS Code basics you need

- **Open the folder, not a file:** `File > Open Folder…` and pick your kit
  folder (e.g. `my-cv-kit/`). The agent, the CSS, and all paths assume this.
- **Markdown preview of any .md:** open the file, `Ctrl+Shift+V` — this is how
  you see what your CV will look like without exporting.

## 1. Files YOU edit (in priority order)

| File | When | What you do |
|---|---|---|
| `kb/kb-01..kb-07` | setup (main work) | replace every `{{PLACEHOLDER}}` with your real career facts |
| `.vscode/settings.json` | setup, once | the 2-line markdown-pdf wiring (see `pdf-export.md`) |
| agent config file (per your agent) | setup, once | paste AGENT.md, from `install-per-agent.md` |
| `markdown-pdf.css` | only if you want a different look | fonts, sizes, margins; you rarely need to |

## 2. Editing the kb files (the main work)

For each of the 8 files in `kb/`:

1. Open it in the editor.
2. Scroll: every `{{PLACEHOLDER}}` in `{{DOUBLE_CURLY}}` brackets is a field
   to fill. Above many fields sits a short checklist comment telling you what
   a good entry looks like.
3. Type your real fact over the brackets, then **delete the brackets**.
4. Some sections contain whole example blocks inside
   `<!-- DELETE-THIS-BLOCK-... -->` comments: delete the whole commented block
   after writing your own equivalent (the comments are instructions, not output).
5. Save (`Ctrl+S`). Repeat.

Checklist per file (full field-by-field details: `kb-templates/README.md`):

- kb-01 identity: name, contact, positioning, target roles
- kb-02 + kb-03 experience: one block per employer, exact format for the
  header line, bullets with real numbers
- kb-04 education + full skills inventory by category
- kb-05a + kb-05b projects: name, Stack line (exact technologies), 1-2 result
  bullets, URL (public) or "NO LINK (private)"
- kb-06 URLs list + tailoring guide + email-template fields
- kb-07 fixed lines + your hard rules (what must NEVER appear about you)

Honesty rules while editing: only real numbers; exact dates; if a repo is
private, mark it NO LINK; the agent is forbidden from inventing anything, so
whatever you leave out simply never appears.

## 3. What you do NOT edit by hand

- `output/` — written and overwritten by the agent. Fine to open and read,
  fine to export the PDF from it, but corrections belong in the kb + a new
  agent run (or a manual override when the file is final).
- `markdown-pdf.css` placement: never move it out of the root.
- Anything inside `.opencode/`, `.claude/`, `.cursor/` beyond what
  `install-per-agent.md` tells you to paste.

## 4. Everyday loop with the agent (no VS Code editing)

From a terminal inside the kit folder (or the agent's chat):

- paste a JD → agent writes the tailored CV to `output/{{YOUR_NAME}}.md`
- ask follow-ups in plain language: "make the summary tighter", "lead with my
  Kubernetes work", "now the application email for this post"
- open the output file in VS Code → `Ctrl+Shift+V` to preview → export the
  PDF (right-click → `markdown-pdf: Export (pdf)`)

Small tweak you make yourself: edit the output .md directly for one-off word
changes. But anything asked in a NEW chat must come from the kb, so update
the kb too if you want the change kept long-term.

## 5. DOS and DON'TS for the new person

- DO start a fresh chat per job application.
- DO re-read the kb to the agent ("re-read kb-06 and kb-07") after updating them.
- DO run the installation check from guides/README.md Step 6 after changing
  any instructions or config.
- DON'T delete kb-07 even if short: it is the agent's rule book.
- DON'T let the agent "add" experience you did not confirm: the REPO-SCAN
  mode always proposes, you always confirm.
- DON'T paste the PDF back to the agent: it cannot read PDFs. The .md is
  the deliverable.
