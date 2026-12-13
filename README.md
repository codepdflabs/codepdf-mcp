# CodePDF MCP Server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for **CodePDF**: create PDF templates,
inferred data models, Draft 2020-12 JSON Schema, and runnable code for **23 PDF libraries across 8 runtimes**,
edit `.pdftemplate` files incrementally, and share zero-knowledge encrypted previews.

- **Endpoint (Streamable HTTP):** `https://mcp.codepdf.dev` (alias: `https://codepdf.dev/api/mcp`)
- **Auth:** none required (optional `X-API-Key` header for higher limits)
- **Protocol versions:** 2025-06-18, 2025-03-26, 2024-11-05
- **MCP Registry name:** `dev.codepdf/codepdf`
- **Docs:** https://codepdf.dev/mcp

## Glama MCP Connector & Inspector

[![CodePDF MCP connector](https://glama.ai/mcp/connectors/dev.codepdf/codepdf/badges/score.svg)](https://glama.ai/mcp/connectors/dev.codepdf/codepdf)

View CodePDF on Glama ([MCP Connector](https://glama.ai/mcp/connectors/dev.codepdf/codepdf) · [Server Listing](https://glama.ai/mcp/servers/codepdflabs/codepdf-mcp)) to:
- Browse all 4 tool schemas and inspect the live quality & uptime score
- Test the server online using [Glama MCP Inspector](https://glama.ai/mcp/inspector) before connecting your client

## Tools

| Tool | Purpose |
|---|---|
| `discover_templates` | Search CodePDF's 100 built-in PDF templates across 17 categories by use case or keywords before building from scratch |
| `create_template` | Create a PDF template (including Charts, SVG Vectors, Multi-Column layouts, Footnotes, tables, KPIs, QR/barcodes, and empty interactive AcroForm fields), data model, Draft 2020-12 JSON Schema and tech-stack-matched runnable code in one call |
| `edit_template` | Incrementally edit a `.pdftemplate` or bootstrap one from existing PDF code (never pre-fills newly added/modified AcroForm fields) |
| `share_template` | Create a zero-knowledge encrypted share / live preview link |

## Supported Languages & PDF Libraries (23 Engines across 8 Runtimes)

| Language / Runtime | Supported PDF Libraries |
|---|---|
| **JavaScript / TypeScript (Node.js & Browser)** | `@react-pdf/renderer`, `pdf-lib`, `jsPDF`, `pdfmake`, `PDFKit`, `Puppeteer`, `Playwright`, `HTML / Print CSS` |
| **Python** | `ReportLab`, `WeasyPrint`, `fpdf2`, `xhtml2pdf` |
| **PHP** | `Dompdf`, `TCPDF`, `FPDF` |
| **Rust** | `printpdf`, `lopdf`, `pdf-writer` |
| **Go** | `gpdf`, `gofpdf` |
| **C# / .NET** | `QuestPDF` |
| **Java** | `Apache PDFBox` |
| **Ruby** | `Prawn` |

> **AcroForm Privacy Guarantee:** Interactive AcroForm fields (`FormTextField`, `Checkbox`, `RadioButton`, `Dropdown`, `Signature`) are never pre-filled with sample data or bound to `dataModel` by MCP — they remain empty for the person filling out the PDF.

## Install

**Cline** (`cline_mcp_settings.json`)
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

**Claude Code**
```bash
claude mcp add --transport http codepdf https://mcp.codepdf.dev
```

**Cursor** (`~/.cursor/mcp.json`)
```json
{ "mcpServers": { "codepdf": { "url": "https://mcp.codepdf.dev" } } }
```

**VS Code / GitHub Copilot** (`.vscode/mcp.json`)
```json
{ "servers": { "codepdf": { "type": "http", "url": "https://mcp.codepdf.dev" } } }
```

**OpenAI Codex** (`~/.codex/config.toml`)
```toml
[mcp_servers.codepdf]
url = "https://mcp.codepdf.dev"
```

**Gemini CLI**
```bash
gemini extensions install https://github.com/codepdflabs/codepdf-gemini-extension
```

**Claude Desktop / claude.ai:** Settings → Connectors → Add custom connector → `https://mcp.codepdf.dev`

## Files in this repository

- `server.json`: official [MCP Registry](https://registry.modelcontextprotocol.io) manifest
- `server-card.json`: MCP server card (also served at `https://codepdf.dev/.well-known/mcp/server-card.json`)
- `mcp.json`: discovery manifest (also served at `https://codepdf.dev/.well-known/mcp.json`)
- `glama.json`: [Glama MCP Directory](https://glama.ai/mcp/servers) maintainer verification manifest
- `llms-install.md`: step-by-step zero-install setup guide for AI agents (including Cline)
- `logo.png`: 400×400 PNG server icon

## Other CodePDF repositories

- [`feedback`](https://github.com/codepdflabs/feedback): Public issue tracker, bug reports, feature, library & template requests for CodePDF (https://codepdf.dev).
- [`codepdf-skills`](https://github.com/codepdflabs/codepdf-skills): Official CodePDF Agent Skills — generate PDF templates and runnable PDF code across 23 PDF libraries in 8 languages.
- [`codepdf-claude-plugin`](https://github.com/codepdflabs/codepdf-claude-plugin): CodePDF plugin and marketplace for Claude Code.
- [`codepdf-cursor-plugin`](https://github.com/codepdflabs/codepdf-cursor-plugin): CodePDF plugin for Cursor (MCP server, rules and skill).
- [`codepdf-codex-plugin`](https://github.com/codepdflabs/codepdf-codex-plugin): CodePDF plugin for OpenAI Codex (MCP server and skill).
- [`codepdf-antigravity-plugin`](https://github.com/codepdflabs/codepdf-antigravity-plugin): CodePDF plugin for Google Antigravity (MCP config, rules and skill).
- [`codepdf-gemini-extension`](https://github.com/codepdflabs/codepdf-gemini-extension): CodePDF extension for Gemini CLI.
- [`codepdf-vscode`](https://github.com/codepdflabs/codepdf-vscode): CodePDF MCP setup and Copilot instructions for VS Code / GitHub Copilot.
- [`codepdf-chatgpt-app`](https://github.com/codepdflabs/codepdf-chatgpt-app): CodePDF ChatGPT app: Custom GPT OpenAPI action and Apps SDK widget.
- [`opencode-codepdf`](https://github.com/codepdflabs/opencode-codepdf): CodePDF plugin for OpenCode.
- [`pi-codepdf`](https://github.com/codepdflabs/pi-codepdf): CodePDF package for the Pi coding agent.

## License

MIT. The hosted service is subject to the [CodePDF terms](https://codepdf.dev/terms).
