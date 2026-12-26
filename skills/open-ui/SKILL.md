---
name: open-ui
description: Look up real-world UI interaction and motion references (gestures, components, app behavior) from the 21ar/open-ui collection before building or critiquing an interaction. Use when designing a gesture, transition, sheet, menu, or effect and a concrete reference from a shipped app would help.
---

# Open UI lookup

Source: https://github.com/21ar/open-ui (no license file, so reference only: never copy its files or media into a project or repo).
The collection is huge (about 17k files). Never clone it. Fetch single files on demand:

`gh api repos/21ar/open-ui/contents/<path> --jq .content | base64 -d`  (or `https://raw.githubusercontent.com/21ar/open-ui/main/<path>`)

1. Read `AI.md` for the current lookup rules.
2. Find a reference: `APPS.md` (by product), `browse/tags.md` (by gesture, component, effect), or `guides/index.json` (machine lookup; values are repo paths).
3. Open `guides/references/<reference_code>/DESIGN.md` for one close match, plus one that handles a different constraint. Prefer the same input method and surface size as the target.
4. Before coding, settle: states, layout anchor, motion timing (gesture tracking vs release), visual style mapped to the project's own design system, accessibility.

Build in the user's design system and with original assets. Say which reference you used.
