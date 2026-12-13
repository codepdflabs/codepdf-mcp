# Installing CodePDF MCP Server in Cline

CodePDF MCP is a **free, zero-login remote Streamable HTTP MCP server** hosted on Cloudflare Workers. There is nothing to clone, compile, or install locally, and **no API key or OAuth login is required**.

## Step 1 — Add to `cline_mcp_settings.json`

Add the `codepdf` entry under `mcpServers` in Cline's `cline_mcp_settings.json` file (accessible via **Cline → MCP Servers → Configure → Configure MCP Servers**):

```json
{
  "mcpServers": {
    "codepdf": {
      "type": "streamableHttp",
      "url": "https://mcp.codepdf.dev",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

> **Important:** Use `"type": "streamableHttp"` (camelCase). Do **not** install npm/pip packages or run local binaries — the endpoint is fully hosted and stateless.

## Step 2 — Verify Connection

Once saved, Cline connects automatically and discovers 4 tools, 3 resources, and 2 prompts:

- `discover_templates` (`readOnlyHint: true`) — Search built-in PDF templates by use case or category.
- `create_template` (`readOnlyHint: true`) — Build a multi-page PDF template (`.pdftemplate`), Draft 2020-12 JSON Schema, and tech-stack-matched runnable source code across 23 PDF libraries in 8 languages.
- `edit_template` (`readOnlyHint: true`) — Incrementally edit an existing `.pdftemplate` file or bootstrap one from existing PDF code.
- `share_template` (`readOnlyHint: false`) — Opt-in tool that creates a zero-knowledge AES-GCM encrypted live PDF preview or share link (only call when the user explicitly requests a preview or share link).

Optional smoke check: call `discover_templates` with `{"query": "invoice", "limit": 3}` and confirm it returns matching templates.

## Optional Configuration

- **Fallback endpoint alias:** `https://codepdf.dev/api/mcp` (identical Streamable HTTP handler).
- **Authentication:** None required. No environment variables or secrets are needed.
- **Documentation & Privacy:** https://codepdf.dev/mcp · https://codepdf.dev/privacypolicy
