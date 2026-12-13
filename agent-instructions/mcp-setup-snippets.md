# GitHub MCP setup — let the agent see YOUR repositories

MCP (Model Context Protocol) is the standard way code agents connect to
external tools. The GitHub MCP gives the agent two abilities: list/read YOUR
public (and, only if you grant scope, private) repositories — languages,
READMEs, topics, commit activity — and check facts instead of guessing. It
powers the REPO-SCAN mode (recommended positions from real repos).

No GitHub MCP = the kit still works; REPO-SCAN falls back to your kb files.

## 1. Create the token (once, 3 minutes)

1. GitHub.com → your avatar → **Settings** → **Developer settings**
   → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**
2. Repository access: **All repositories** (or only the ones you want scanned)
3. Permissions/Meta: leave everything **read-only**; a read-only token is
   enough for REPO-SCAN (no write scopes, ever).
4. Set an expiry you can remember; generate; copy the token
   (starts `github_pat_...`). Anyone with this token reads those repos —
   NEVER commit it to a repo, never paste it into a chat.

## 2. Pick the server, then paste the config for YOUR agent

Two common options:

- **A. Local Node server** (below; run from the terminal, needs Node.js):
  `@modelcontextprotocol/server-github`, env var `GITHUB_PERSONAL_ACCESS_TOKEN`.
- **B. Official GitHub MCP server** (more tools, Docker or remote):
  see https://github.com/github/github-mcp-server for the exact run command if
  you outgrow option A. Option A is enough for this kit.

### opencode — `.opencode/opencode.json`

```json
{
  "mcp": {
    "github": {
      "type": "local",
      "command": ["npx", "-y", "@modelcontextprotocol/server-github"],
      "environment": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "github_pat_REPLACE_ME"
      }
    }
  }
}
```

### Claude Code / most editors — `.mcp.json` at workspace root

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "github_pat_REPLACE_ME" }
    }
  }
}
```

Claude Code also accepts: run `claude mcp add github -- npx -y
@modelcontextprotocol/server-github` (set-and-forget CLI).

### Cursor — `~/.cursor/mcp.json` (global) or `project-root/.cursor/mcp.json`

Same JSON shape as `.mcp.json` above.

### GitHub Copilot (VS Code) — `project-root/.vscode/mcp.json`

```json
{
  "servers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "github_pat_REPLACE_ME" }
    }
  }
}
```
Enable it in VS Code: Command Palette → `MCP: List Servers` → set `github`
to Running (or just open the file and press Start in the codelens).

### Gemini CLI — `~/.gemini/settings.json`

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "github_pat_REPLACE_ME" }
    }
  }
}
```

## 3. Install Node.js if needed + restart

- The snippets run `npx` — it needs Node.js ≥ 18 (nodejs.org).
- Replace `github_pat_REPLACE_ME` with your real token.
- **Restart the agent / VS Code** after any of these files change.

## 4. Verify (30 seconds)

Inside the agent, say:

> Use the GitHub MCP to list my repositories with each one's primary language.

Success: real repo names, nothing invented. If it errors: token wrong/revoked,
npm missing, or server file not picked up (wrong location for your agent —
check its MCP docs; paths above match each agent's documented location).
