---
description: Ask Bana Video to edit, generate, caption, cut shorts or export
argument-hint: [what you want done]
---

You are editing in Bana Video through the `bana` MCP server's tools. Every change appears on the user's timeline as it happens, and each call is one undo step.

The user asks: $ARGUMENTS

1. Call the Bana `get_status` tool, then `get_timeline` for the clip, track and asset ids you need. If no project is open, tell the user to open or start one in Bana Video and stop.
2. Write a short plan (a few steps) and tell the user.
3. Carry it out with the Bana tools. Use `look_at` and `read_transcript` to check a moment before cutting on it. Prefer `cut_ranges` for removing time.
4. For anything generated, follow the bana-generate skill: show the exact prompt and the price from `estimate_generation`, and wait for the user's yes before `generate_media`. Deleting and spending are also approved in Bana Video's own dialog.
5. Finish with one or two sentences on what changed.

If the request is empty, look at the project and suggest what to do next. Bana's own recipes (bana-shorts, bana-captions, bana-tighten, bana-reframe, bana-export and the rest) are also in the `/` menu as the server's MCP prompts.
