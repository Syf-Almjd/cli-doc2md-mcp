# cli-doc2md-mcp

**An MCP server that lets Claude Desktop, Claude Code and other MCP clients read local PDF, Word, Excel, PowerPoint, EPUB, HTML, ZIP and code files as compact, LLM-ready Markdown.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/cli-doc2md-mcp)](https://github.com/Syf-Almjd/cli-doc2md-mcp/commits/main)
[![Stars](https://img.shields.io/github/stars/Syf-Almjd/cli-doc2md-mcp?style=flat)](https://github.com/Syf-Almjd/cli-doc2md-mcp/stargazers)
[![Node >=18](https://img.shields.io/badge/node-%3E%3D18-339933?logo=nodedotjs&logoColor=white)](package.json)
[![MCP](https://img.shields.io/badge/protocol-Model%20Context%20Protocol-6e56cf)](https://modelcontextprotocol.io/)
[![Web app](https://img.shields.io/badge/web%20app-markdownify.qzz.io-00dc82)](https://markdownify.qzz.io/)

## What it does

When you ask an AI assistant about a local document, the raw file is either unreadable to it or full of layout noise. `cli-doc2md-mcp` runs on your machine over stdio and exposes one MCP tool, `parse_local_file`. The assistant passes a file path; the server extracts the content, converts it to Markdown, and applies optional "squeezing" rules (strip image markup, strip link URLs, collapse blank lines, compact table padding) before returning it.

It is the command-line companion of [MarkDownify](https://github.com/Syf-Almjd/MarkDownify), the in-browser converter, and shares its optimization rules.

> **A note on token savings.** The project's tagline mentions up to 70% fewer tokens. That is a target figure from the web app's design, not a benchmark of this server: savings depend on the document, and on small or already-clean files they can be zero or negative. `scripts/test-file.js` prints the measured character and estimated-token difference for any file you give it.

## Features

- **One tool, `parse_local_file`**, with per-call switches: `stripImages`, `stripLinks`, `collapseWhitespace`, `compactTables` (all default to `true`).
- **Formats**: PDF (text per page), DOCX, XLSX/XLS/CSV, PPTX (one section per slide), EPUB, HTML, ZIP (members converted recursively, unsupported binaries skipped), and plain text or source code (`.txt`, `.md`, `.log`, `.json`, `.js`, `.ts`, `.py`, `.go`, `.rs`, `.yml` and more).
- **Local only**: parsing uses Node libraries in-process; the server makes no network calls.
- **Diagnostic CLI**: `scripts/test-file.js` converts a file from the terminal and reports before/after size.

## Architecture

```mermaid
flowchart LR
    C["MCP client: Claude Desktop / Claude Code / Inspector"] -->|"stdio JSON-RPC: parse_local_file(filePath, rules)"| S["index.js: MCP Server"]
    S --> R{"file extension"}
    R -->|".docx"| A["mammoth + turndown"]
    R -->|".xlsx .xls .csv"| B["SheetJS"]
    R -->|".pptx .epub"| D["JSZip + XML/XHTML parsing"]
    R -->|".pdf"| E["pdfjs-dist"]
    R -->|".html .htm"| F["turndown"]
    R -->|".zip"| G["JSZip: route each member recursively"]
    R -->|"text / code"| H["fenced code block"]
    A --> M["raw Markdown"]
    B --> M
    D --> M
    E --> M
    F --> M
    G --> M
    H --> M
    M --> Q["optimizeMarkdown(): strip images, strip links, compact tables, collapse whitespace"]
    Q -->|"text content"| C
```

## Tech stack

| Area | Technology |
|---|---|
| Runtime | Node.js 18+ (ES modules) |
| Protocol | `@modelcontextprotocol/sdk` (stdio transport) |
| Parsing | `mammoth`, `xlsx` (SheetJS), `jszip`, `pdfjs-dist`, `turndown` |

## Project structure

```text
cli-doc2md-mcp/
├── index.js                     # MCP server: tool definition, format router, optimizer
├── scripts/test-file.js         # CLI to try a conversion without an MCP client
├── claude_desktop_config.json   # config template (edit the path)
├── .env.example                 # documented defaults (see note below)
└── package.json
```

## Getting started

Prerequisites: Node.js 18 or newer.

```bash
git clone https://github.com/Syf-Almjd/cli-doc2md-mcp.git
cd cli-doc2md-mcp
npm install
```

### Try it from the terminal

```bash
node scripts/test-file.js /path/to/document.docx
```

### Debug with the MCP Inspector

```bash
npx -y @modelcontextprotocol/inspector node index.js
```

### Register with Claude Desktop

Edit `claude_desktop_config.json` (macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`, Windows: `%APPDATA%\Claude\claude_desktop_config.json`), then fully restart Claude Desktop:

```json
{
  "mcpServers": {
    "cli-doc2md-mcp": {
      "command": "node",
      "args": ["/absolute/path/to/cli-doc2md-mcp/index.js"]
    }
  }
}
```

### Register with Claude Code

```bash
claude mcp add cli-doc2md-mcp -- node /absolute/path/to/cli-doc2md-mcp/index.js
```

## Usage

Ask naturally; the assistant decides to call the tool:

- "Parse /Users/me/sales.xlsx and tell me which month performed best."
- "Read ./logs/app.log and tell me why the server crashed."
- "Extract /Users/me/project.zip and review the backend architecture."

Tool parameters:

| Parameter | Type | Default | Effect |
|---|---|---|---|
| `filePath` | string (required) | | Path to the file; resolved to an absolute path |
| `stripImages` | boolean | `true` | `![alt](url)` becomes `[Image: alt]` |
| `stripLinks` | boolean | `true` | `[text](url)` becomes `text` |
| `collapseWhitespace` | boolean | `true` | Max two consecutive newlines, trailing spaces trimmed |
| `compactTables` | boolean | `true` | Removes cell padding in Markdown tables |

Example: "Parse terms.html with `stripLinks` set to false, I need the URLs."

## Troubleshooting

- **No plug icon / tool missing in Claude Desktop.** Check `~/Library/Logs/Claude/mcp-server-cli-doc2md-mcp.log` (macOS) or `%APPDATA%\Claude\Logs\` (Windows).
- **`command not found: node`.** Use the absolute path to `node` (`which node`) in the `command` field.
- **`Cannot find module '@modelcontextprotocol/sdk'`.** Run `npm install` in the repository folder.
- **`Cannot polyfill DOMMatrix` warnings at startup.** They come from `pdfjs-dist` looking for the optional `canvas` package; text extraction still works.
- **Smoke test.** `node index.js` waits on stdin and logs `[CLI Doc2MD MCP] Connected on stdio transport.` to stderr. Press Ctrl+C to exit.

## Security and privacy

- Runs locally with the permissions of your user account; it can read any file that account can read, so only connect it to clients you trust.
- No outbound network calls are made by the server.

## Status

Version 1.0.0, a small and working tool. Known limitations: PDF extraction is text-only (no OCR, layout is approximated by lines), and `.env.example` documents planned defaults that the server does not read yet (the defaults live in `index.js`). See [CHANGELOG.md](CHANGELOG.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

## More projects

- [Ravel](https://github.com/Syf-Almjd/Ravel): zero-trust security gateway for LLM agents
- [agentic-clean-coded](https://github.com/Syf-Almjd/agentic-clean-coded): template where people and AI agents ship together
- [flutter_clean_coded](https://github.com/Syf-Almjd/flutter_clean_coded): feature-first Clean Architecture starter
- [dart_secure](https://github.com/Syf-Almjd/dart_secure): Flutter security toolkit on pub.dev

## Author

Built by **Saif Almajd**, full-stack and AI engineer. GitHub: [@Syf-Almjd](https://github.com/Syf-Almjd). Also see [MarkDownify](https://github.com/Syf-Almjd/MarkDownify).
