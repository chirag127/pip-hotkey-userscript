---
type: Reference
description: Checks available for pip-hotkey and their healthy output.
tags: [userscript, commands]
generated: { by: claude-code, at: 2026-12-07 }
---

# Commands

There is no package.json, build or test suite.

## Syntax check
```sh
node --check pip-hotkey.user.js
```
Healthy output: nothing, exit code 0. Verified 2026-12-07.

## Manual test
Install the raw file in Tampermonkey, Violentmonkey or ScriptCat. Open a page with a video and press Alt+P. The video enters PiP. Press again to exit.
