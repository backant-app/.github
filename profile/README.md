# Backant

> **Any coding agent. Any frontend. One backend standard.**

Backant is an export-first TypeScript backend platform combining typed MongoDB models, a 10-node visual Flow DAG engine, multi-tenant Application Auth & Organizations, Redis/BullMQ background jobs, Cloudflare R2 storage, built-in HTML→PDF & Whisper STT, and SSE Live Queries — designed for human engineers and AI coding agents.

## Quick Start

```bash
npm install -g backant-cli
backant login
backant skill sync --global
backant init my-saas --template saas --link
backant dev
```

### Connect via MCP (Claude Code, Cursor, Antigravity, Codex, Windsurf)

```bash
# Claude Code
claude mcp add backant -- npx -y backant-cli mcp
```

```json
{
  "mcpServers": {
    "backant": {
      "command": "npx",
      "args": ["-y", "backant-cli", "mcp"]
    }
  }
}
```

## Public Repositories

| Repository | Purpose | npm / Release |
|---|---|---|
| [`backant-cli`](https://github.com/backant-app/backant-cli) | Official CLI, AI agent `SKILL.md` sync, NDJSON `data export`, and built-in stdio MCP server | [`backant-cli`](https://www.npmjs.com/package/backant-cli) |
| [`backant-auth-sdk`](https://github.com/backant-app/backant-auth-sdk) | TypeScript client for Application Auth, OAuth, TOTP MFA, Organizations & Cloudflare R2 Storage | [`@backant-app/auth-sdk`](https://www.npmjs.com/package/@backant-app/auth-sdk) |
| [`live-sdk`](https://github.com/backant-app/live-sdk) | Type-safe Server-Sent Events (SSE) Live Query SDK & React hooks | [`@backant-app/live-sdk`](https://www.npmjs.com/package/@backant-app/live-sdk) |
| [`backant-desktop`](https://github.com/backant-app/backant-desktop) | Native macOS SwiftUI menu bar & control center powered by `backant-cli` | [GitHub Releases](https://github.com/backant-app/backant-desktop/releases) |
| [`backant-examples`](https://github.com/backant-app/backant-examples) | CI-validated Contract v2 reference backends (`saas-tasks`, `ai-doc-pipeline`) | GitHub Actions CI |

## Machine-Readable AI Knowledge Layer

- **Docs:** https://backant.app/docs/
- **MCP Server Guide:** https://backant.app/docs/mcp.html
- **AI Discovery Map:** https://backant.app/llms.txt · https://backant.app/llms-full.txt
- **OpenAPI 3.1 Spec:** https://backant.app/openapi.json
- **Technical Comparison (vs. Convex, Supabase, Appwrite, Encore.ts, Firebase):** https://backant.app/docs/compare.html
- **Security & VDP:** https://backant.app/docs/security.html · https://backant.app/.well-known/security.txt
- **Public Roadmap:** https://backant.app/docs/roadmap.html
