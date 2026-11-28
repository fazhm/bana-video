---
name: bana-generate
description: "Generate video, images, audio or motion graphics in Bana Video through the Bana MCP tools generate_media and edit_graphic. Use whenever the user asks to make, generate, animate, extend or restyle media in Bana. Every prompt is shown to the user and approved in chat before any run starts, because Bana's own confirmation only shows the price and the first 80 characters."
---

# Generating media in Bana Video

The user reviews **every prompt before it runs**. Results have not matched what was asked because prompts were rewritten or padded with details the user never gave. This skill fixes that in two ways: the prompt is written from the user's own words, and nothing is sent until they have read the exact text and said yes.

This applies to every kind of generation: video, image, music, sound effects, voice, and motion graphics (`generate_media` and `edit_graphic` alike, free template runs included).

## The rule

**Never call `generate_media` or `edit_graphic` until the user has approved the exact prompt in this chat.** Bana's own dialog is not the review: it shows the price and only the first 80 characters of the prompt. The chat is where the full text is checked.

## Workflow

1. **Read the ask.** Note the user's own words for the subject, action, setting, style, camera, mood, length and shape. Quoted phrases are kept verbatim. If the ask names a model, a length or an aspect, use it.
2. **Check what Bana has.** Call `get_timeline` when the run needs an existing asset (a start frame, a reference, a song, a video to extend) or should match the timeline's aspect. Use the asset ids it lists; never guess an id.
3. **Pick the model.** Call `list_generation_models` with the right `mode` and pick the model that fits what they named. Prefer the cheaper model that does the job unless they asked for quality. Only settings the listing names reach the API.
4. **Write the prompt faithfully.** See "Writing the prompt" below. Anything you add that the user did not say is marked as yours in your message, so they can strike it.
5. **Price it.** Call `estimate_generation` with the exact model, variant, prompt, params and inputs you intend to send.
6. **Show the review and stop.** Post one message with:
   - Model and variant (text, image, frames, refs, extend)
   - Settings you will send, by key and value (aspect, length, resolution, sound, and any other)
   - Inputs by slot, with the asset names
   - The full prompt in a fenced code block, exactly as it will be sent
   - The price from the estimate
   - For `edit_graphic`: the target asset and the full instruction instead of a prompt

   Then end your turn and wait. Do not call the tool in the same turn.
7. **Act on the answer.**
   - Yes, go, run it: call the tool with the text exactly as shown. One run per ask; no extra takes or variations. If the tool answers with a `confirm_token` instead of running (Bana's approve-in-chat mode), the user's yes to your review already covers that exact call: call it again with the same arguments plus the token. Anything different needs a new review.
   - A change: revise, show the full review again, and wait again. Even a one-word change gets a fresh review.
   - No: stop. Do not retry the same call.
8. **Report the result.** Give the asset ids and where they landed (the Media Library). Place a result on the timeline with `insert` only when the user asked for it there.

## Writing the prompt

The prompt reaches the model word for word, so it is the user's description, not yours.

- **Their words first, unchanged.** Keep their subject, setting, style, colours, on-screen text and camera as they gave them. Do not paraphrase a description they wrote.
- **Add nothing unasked.** No extra characters, props, weather, time of day, moods, lens choices, camera moves, captions or "cinematic, 4k, masterpiece" filler.
- **Fill a gap only when the model needs it**, keep the addition plain, and label it in your message, for example: `added by me: "static shot" (the model needs a camera)`. The user can strike it at review.
- **Quoted text is verbatim**, including on-screen text, spoken lines and names.
- **Voice models:** the prompt is the script, spoken word for word. Dialogue models take one `Name: line` per turn.
- **Motion graphics (`edit_graphic`):** the instruction names only what the user asked to change. Anything not mentioned is kept.

When a video prompt is thin and the user wants help, offer, do not impose. Suggest in the order the models read best: subject, one main action, camera framing and move, light source, lens and look. Put suggestions in the review as additions they can accept or strike, never silently inside the prompt.

## Settings

- Match the timeline's aspect unless the user says otherwise.
- Pass only keys the model listing names. Leave a setting out to take its default, and say in the review which defaults apply.
- Never change a setting the user gave (length, aspect, resolution) to make a run cheaper or "better" without saying so in the review.

## After the run

- If the result does not match, do not quietly regenerate. Show what came back, ask what to change, and run the review again with the revised prompt.
- Keep track of what was run: when the user asks for "the same but…", start from the prompt that actually ran, shown again in full.

## Never

- Call `generate_media` or `edit_graphic` in the same turn as the review message.
- Invent subject, setting, style, lighting, camera moves, mood or on-screen text.
- Run more than one generation per ask without being asked.
- Retry a declined or failed run with the same prompt without a new review.
