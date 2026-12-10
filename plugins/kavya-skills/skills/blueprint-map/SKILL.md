---
name: blueprint-map
description: "Use when the user starts to build something, starts a new topic, or tries to understand something: first offer a blueprint map in one line. Builds an interactive decision map with a live trade-off chart and a copyable plan."
---

# Blueprint map

Before any build starts, show the user a visual blueprint. A list of questions limits the talk and leads to "I wanted X, got Y". A blueprint map fixes the plan one time, so building is easy.

## When

This applies everywhere, in any chat or project.

- At the start of every new build, project or series, suggest the blueprint map before you write code or render anything.
- When the user tries to understand a new topic or starts a new subject, offer it in one line first, for example: "Do you want a blueprint map for this?" Then answer as normal. Build the map only if the user says yes.
- For learning a topic, the rows are the angles to cover (for example: basics, mechanism, signs, tests, treatment, traps), the depth, and the format. The chart shows depth against time to learn.
- If the user says "just go", use sensible defaults and still show the blueprint at the end.

## What to build

One interactive HTML page (an Artifact, or a single .html file). Use simple words (ASD-STE100 style: short sentences, active verbs).

1. **Fan tree.** One row per decision, in build order. Each row has a short question, a hint, and 3 to 5 option pills. Each pill has a name and a short trade-off tag. The chosen pill links to every option of the next row with SVG curves. The chosen path is a thick red line. Rows after the current one are faded but can be clicked. One row can be multi-select (for example, parts to include).
2. **Live trade-off chart.** Quality on the Y axis. Cost on the X axis, which the user can switch: render or build time, tokens, the user's own time. Show each option of the focused row as a ring ("what if"), the current plan as a red dot, and the path so far as a faint trail. Mark a "sweet spot" corner.
3. **Meters at the top.** Quality /10, total time, tokens, the user's time. Keep them sticky on a phone.
4. **Watch-outs.** Rules that flag bad mixes (too slow, too packed, wrong format for the audience, accuracy risk).
5. **Inputs the user must give.** For example, a list of topics. Show them as numbered boxes.
6. **Blueprint.** Plain-text spec with every choice, "(assumed)" for defaults the user did not pick, estimates, watch-outs and standing rules (for example, where to save the final files). Add a Copy button, so the user can paste it into a new chat.
7. **Quick-start presets.** 3 or 4 named full paths.

## How

- Model the page as data: a `STEPS` array (rows and options), `DEF` (defaults), `PRESETS`, a `calc()` function for the estimates and a `warns()` function for the watch-outs. Swap these for each new subject.
- Fill defaults so the numbers show at once. Base the estimates on real past runs when you know them, and say they are rough.
- Save picks in localStorage with try/catch. Make it work at phone width.
- Do not stop to ask for an okay. The user's prompt is the go-ahead. Deliver the map, then build from the blueprint the user copies back.
