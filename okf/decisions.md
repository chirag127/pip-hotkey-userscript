---
type: Reference
description: Design decisions evident in the pip-hotkey source.
tags: [userscript, decisions]
generated: { by: claude-code, at: 2026-12-07 }
---

# Decisions

- Replaces Google's "Picture-in-Picture Extension" (stated in `@description`).
- Uses only the standard PiP API; no network, only the `GM_registerMenuCommand` grant.
- Listeners use the capture phase so page handlers are less likely to swallow Alt+P. [GUESS] on intent.
- Hover wins over size so the user can pick a video by pointing at it.
- Blocked cases show a toast instead of failing silently.
- Maintained in its own repo, chirag127/pip-hotkey-userscript, with `@updateURL` for auto-update.
