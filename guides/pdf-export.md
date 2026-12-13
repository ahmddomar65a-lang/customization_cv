# PDF export guide — VS Code "Markdown PDF" extension with markdown-pdf.css

The CV and cover letter are delivered as Markdown `.md` files. You convert the
`.md` to PDF yourself with the VS Code extension
[Markdown PDF (yzane.markdown-pdf)](https://marketplace.visualstudio.com/items?itemName=yzane.markdown-pdf)
plus the `markdown-pdf.css` file that ships with this kit. This guide explains
how the two connect and the one mistake that breaks the design.

## 1. How the extension actually works (30 seconds)

The extension itself does not have a PDF engine inside it. It takes three steps:

1. Reads your `.md` and renders it as HTML with your CSS applied
2. Opens that page in an invisible (headless) Chromium browser
3. Uses Chrome's own print engine to save the page as PDF

So it does convert MD to PDF, but it borrows a browser to do the printing. This
matters only once: **a PC with no Chrome/Edge and no internet will fail the
export** (see troubleshooting).

## 2. Install (once)

1. VS Code → Extensions view (`Ctrl+Shift+X`)
2. Search `markdown pdf` → install **Markdown PDF** (publisher yzane, ~4M installs)
   or run in Quick Open (`Ctrl+P`): `ext install yzane.markdown-pdf`
3. First export needs a Chromium: it uses an installed Google Chrome or
   Microsoft Edge automatically, or auto-downloads one on first use. If your
   machine is offline: install Chrome, or point
   `markdown-pdf.executablePath` at an existing Chrome binary.

## 3. The critical part: wire markdown-pdf.css in workspace settings

The extension does NOT automatically find your custom CSS. You must tell it in
workspace settings. In your kit folder create/edit:

```
my-cv-kit/.vscode/settings.json
```

with:

```json
{
  "markdown-pdf.styles": ["markdown-pdf.css"],
  "markdown-pdf.outputDirectory": "output"
}
```

Rules that make or break the design:

- **`markdown-pdf.css` must sit at the WORKSPACE ROOT** (the folder you opened
  with "Open Folder"). With `markdown-pdf.styles: ["markdown-pdf.css"]` the
  relative path is resolved **from the workspace root folder**. If the file is
  not found there, the export silently falls back to default browser styling:
  bigger headings, blue links, a 2-page CV becomes 4 pages. No error shown.
- Do NOT move or rename the css file inside `kb/` or `output/`; keep the root copy.
- Leave `markdown-pdf.includeDefaultStyles` at its default (`true`): default
  styles load first, your css loads after and overrides them.
- `markdown-pdf.outputDirectory: "output"` puts the PDF next to the `.md`
  deliverable. Remove it if you prefer the PDF next to each source file.
- Optional: `"markdown-pdf.convertOnSave": true` auto-exports PDF on every
  save (restart VS Code after changing it).

## 4. Export (every time)

Open the `.md` file (e.g. `output/{{YOUR_NAME}}.md`) and either:

- right-click inside the editor → `markdown-pdf: Export (pdf)`, or
- `Ctrl+Shift+P` (or `F1`) → type `export` → `markdown-pdf: Export (pdf)`

The PDF appears in the output location; a progress popup confirms. The source
`.md` remains the deliverable and the source of truth: never send the agent a
PDF to review, the agent cannot read PDFs.

## 5. The markdown conventions the CSS expects

`markdown-pdf.css` styles the CV for print: A4, 10pt Arial, uppercase ruled
section headings, tight bullet lists, links printed black. It also enforces a
line-merge rule:

- Two consecutive lines in Markdown merge into one paragraph. Every line that
  must stay on its own line ends with `<br>` (header lines, every Skills
  line, first two Education lines, project name lines).
- `<div class="page"/>` in the markdown forces a page break. Do NOT insert it;
  the CSS paginates so section blocks never split awkwardly. Add it only for a
  deliberate break you asked for.
- `h1` = your name, `h2` = section headings. The CV body never uses
  `###`/`####`; role and project headers are bold lines.

## 6. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| PDF has 3-4 pages, blue links, big default headings | CSS not found: wrong location or settings path | keep `markdown-pdf.css` at workspace root; check `.vscode/settings.json` value; reopen the folder |
| Export button missing | extension not installed / not this extension | install `yzane.markdown-pdf` |
| Export starts then errors | no Chromium usable (none installed AND download blocked) | install Chrome or Edge; or set `markdown-pdf.executablePath` to chrome.exe |
| Auto-download blocked / proxy error | corporate network or proxy | install Chrome locally, or set VS Code `http.proxy`, then retry |
| Lines run together in the PDF | a line ending in `</br>`-free text | that line needs `<br>` at its end in the `.md` |
| Blank/broken PDF | very old extension version | update the extension via Extensions view |
| Sanitization notice about removed HTML | extension v2.x strips unsafe raw HTML by default (`markdown-pdf.sanitize`) | normal for `<script>/<style>/<iframe>` only; `<br>` and `<div class="page"/>` are unaffected |

## 7. Where markdown-pdf.css lives in this kit

- `agent-instructions/markdown-pdf.css`: the copy you ship to a new kit
  (copy to your workspace root in Step 2 of the main README)
- the privately built kit in this repo also keeps its original at the repo
  root and a backup inside `opencode/`: same file, same rules
