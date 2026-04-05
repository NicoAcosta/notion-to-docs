# Notion to Docs

Agent skill for pulling Notion content into local repos — syncing pages, downloading images, exporting to markdown.

## What it does

Fetch Notion pages via MCP tools, download embedded S3 images, convert to local markdown, and generate image descriptions. Handles signed URL expiry, parallel downloads, and XML-to-markdown conversion.

**Supports:** Claude Code, Cursor, Codex, OpenCode, Gemini CLI, Copilot CLI, and any agent that reads AGENTS.md.

## Installation

### Skills.sh
```bash
npx skills add NicoAcosta/notion-to-docs
```

### Claude Code
```
/plugin marketplace add NicoAcosta/agent-skills
```

### Cursor
```
/add-plugin notion-to-docs
```

### Codex / OpenCode
See `.codex/INSTALL.md` or `.opencode/INSTALL.md`.

### Gemini CLI
```bash
gemini extensions install https://github.com/NicoAcosta/notion-to-docs
```

### Manual
Clone this repo and read `skills/notion-to-docs/SKILL.md`.

## License

MIT
