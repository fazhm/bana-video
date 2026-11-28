# Bana Video

Bana Video is a desktop video editor with an AI copilot. This repository holds its public releases and its plugin for Claude Code. The app is at [banavideo.ai](https://www.banavideo.ai).

## Releases

Windows installers are on the [Releases](https://github.com/fazhm/bana-video/releases) page. The app updates itself from here.

## Use Bana from an AI app

Bana Video runs an MCP server, so AI apps can edit your timeline, generate media, cut shorts and export. Every change shows on the timeline as it happens and can be undone. Paid generations and destructive edits always ask you first, and each connection has a daily spending limit ($20 unless you change it in **Account › AI apps**).

### Claude Code

```
/plugin marketplace add fazhm/bana-video
/plugin install bana@bana-video
```

Before starting Claude Code, set `BANA_TOKEN` to an API key. Make one in Bana Video under **Account › AI apps › Create API key**. Bana Video has to be open on the same computer.

The plugin adds:

- `/bana <what you want>`: plan and carry out an edit, a generation or an export.
- The Bana server's own recipes, which are MCP prompts: bana-shorts, bana-captions, bana-tighten, bana-reframe, bana-music, bana-export and more.
- The **bana-generate** skill: every generation prompt is shown to you, with its price, before it runs.

### Claude Desktop

Download the extension from [banavideo.ai/mcp](https://www.banavideo.ai/mcp), or use **Install in Claude Desktop** in Bana Video under **Account › AI apps**.

### ChatGPT and claude.ai (Starter and Creator plans)

Add a custom connector with the URL `https://api.banavideo.com/mcp`, then sign in to Bana and choose **Allow**.

- **claude.ai:** go to Settings › Connectors › Add custom connector.
- **ChatGPT:** go to Settings › Apps & Connectors.

While Bana Video is open on your computer, the AI app edits there. While it's closed, it can still generate images, video and audio from a prompt, and the results land in your Bana library.
