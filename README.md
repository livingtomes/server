# LivingTomes Server

The open knowledge layer for AI agents — MCP-native, git-synced, Markdown-native.

**Status:** early development. This repository is the open MCP server; the [LivingTomes app](https://livingtomes.ai) is the workspace built on top of it. The runtime engine is [EridaniSwift/EridaniHarness](https://eridani.tech) (Swift).

## What it does

- Organizes each project as a **tome**: a folder of Markdown notes, structured data, and idea cards, with per-folder rules that govern how agents interact with it
- Speaks **MCP** so any agent or AI client can read and write the knowledge
- Syncs via **git** — local-first, no cloud lock-in
- Discovery layer connects ideas and sources so agents pull the right context instead of being re-explained

## Install

Coming soon — the server is being migrated and renamed from its earlier internal name.

```
docker run ghcr.io/livingtomes/server   # planned
```

MCP client config (planned shape):

```json
{
  "mcpServers": {
    "livingtomes": { "url": "..." }
  }
}
```

## Links

- Product & docs: https://livingtomes.ai
- Engine: https://eridani.tech
- Company: https://glacio.tech

## License

MIT
