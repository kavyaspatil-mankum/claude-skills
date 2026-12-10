---
name: juice
description: "Use when the user says \"juice\" or asks for Juice by name: send the design brief to the Juice MCP connector and build the result 1:1 as an artifact or file. Needs a Juice account and the Juice MCP connector."
---

# Juice

Juice is a design "taste model" reached through the **Juice MCP** connector (tools named `mcp__Juice_MCP__*`; load them with ToolSearch query `Juice_MCP` if deferred). It turns a brief into one finished, designed HTML page with its own photographs. That page is the design direction. Claude builds from it and does not restyle it.

**Requirement:** this skill only works when the Juice MCP connector is connected to a Juice account. Without it, the skill does nothing.

## When to use

- Only when the user says "juice" (any case) or names Juice. Do NOT route other design, slide, note or document requests through Juice on your own: each generation costs the user credits.
- If the connector is missing or returns 401, tell the user to connect or reconnect "Juice MCP" in their connector settings. Do not design by hand as a substitute without asking.

## Before generating

1. Call `get_account`. Tell the user the cost of one design and the credits left, in one line. If a request needs several directions (`count` > 1), say the total before starting.
2. Write the brief close to the user's own words, with the real facts they gave (names, dates, numbers). Add no style, palette or sections they did not ask for. Never invent facts, prices or names.

## Generate

1. `create_generation` with `prompt` (plus `images` for logos or screenshots, `reference_ids` to extend an earlier look, `count` up to 4 for options).
2. `wait_for_generation` until `status` is `completed` (call again if `timed_out`).
3. `get_generation_download_url`, then download `html_url` to disk. Download every hosted image in the HTML into `images/`, rewrite those URLs to relative paths with a script (never retype the HTML), and publish `index.html` and `images/` together.
4. If downloads are blocked, fall back to `get_generation_html` and warn that photos may show blank.

## Using the result

- One page asked for: use it 1:1. Change only what the user asks to change.
- Several screens or pages in one look (an app, a site, a deck): use the Juice page as the design system (fonts, colours, spacing, components, photo treatment) and build the other screens from it. Call Juice again with `reference_ids` only when a screen needs decisions the first page cannot answer.
- Other media: if the user says "ppt", build an actual .pptx that carries the Juice design across (type, palette, proportions, imagery). Same for posters, PDFs and emails.
- Facts are the user's: if the page states a name, date, number or claim the user did not give, replace it with theirs or remove it and say so.
- Tools the user will fill in must still save their entries where Claude can read them back.
- Look at the finished result (screenshot top to bottom) before reporting.

## Reply

Keep it brief: what was made, credits used, anything left open. Do not walk through the steps.

## Errors

- 402 INSUFFICIENT_FUNDS: nothing was made. Point the user to their Juice billing page.
- 429: too many running. Wait a few seconds and retry.
- REQUEST_NOT_ALLOWED: the brief needs rewording.
