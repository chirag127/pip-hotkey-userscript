---
type: Architecture
description: Structure and runtime flow of pip-hotkey.user.js.
tags: [userscript, picture-in-picture, architecture]
generated: { by: claude-code, at: 2026-12-07 }
---

# Architecture

The script is one IIFE in `pip-hotkey.user.js`. It runs on all pages (`@match *://*/*`) at `document-idle`.

## Flow
- A capture-phase `mouseover` listener stores the last hovered `<video>`. It is never cleared, so it stays the target while it remains in the document.
- A capture-phase `keydown` listener fires on Alt+P (no Ctrl or Meta). It does nothing while focus is in an input, textarea, select or contenteditable element.
- `GM_registerMenuCommand` adds "Toggle Picture-in-Picture" when the grant is available.
- `toggle()` exits PiP if any element is in PiP. Otherwise it calls `target()` and `requestPictureInPicture()`.

## Target selection
1. The last hovered video, if still in the document.
2. Else the largest playing video (`!paused && readyState > 0`), by client area.
3. Else the largest video on the page.

## Feedback
`toast()` shows a fixed div at the bottom right for 2 seconds. Messages: no video found, PiP disabled, video not ready, or `PiP failed: <error>`.
