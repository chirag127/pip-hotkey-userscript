# pip-hotkey

Picture-in-Picture Hotkey userscript. It toggles Picture-in-Picture on the
hovered, playing or largest `<video>` with Alt+P or the userscript manager
menu entry "Toggle Picture-in-Picture".

- Repo: `chirag127/pip-hotkey-userscript` (public, MIT).
- Registered as a child repo of the userscripts collection
  (`chirag127/userscripts`, path `scripts/pip-hotkey`).

## Layout

- `pip-hotkey.user.js`: the whole userscript (metadata block and code).
- `README.md`: install, usage and notes.
- `okf/`: durable knowledge (OKF v0.3). Start at `okf/index.md`.
- `LICENSE`: MIT.

## Commands

There is no package.json, build step, test suite or CI in this repo.

Syntax check (the only automated check):

```sh
node --check pip-hotkey.user.js
```

Healthy output: nothing printed, exit code 0.

Manual test: install the raw file in Tampermonkey, Violentmonkey or
ScriptCat. Open a page with a video and press Alt+P. The video enters PiP.
Press Alt+P again to exit.

The collection repo runs `pnpm run validate`, `pnpm test` and
`pnpm run build` over all scripts, including this one's metadata.

## Constraints

- Keep the script dependency-free and local only: no network calls, and
  only the `GM_registerMenuCommand` grant.
- No floating launcher or unsolicited panel. The only UI is a short toast
  shown after the user presses Alt+P or uses the menu entry.
- Keep `@updateURL` and `@downloadURL` pointing at the raw `main` file so
  installs auto-update. Bump `@version` on every behavior change.
- Do not fire the hotkey while the user types in an input, textarea,
  select or contenteditable element.
- Commit and push here first, then update the gitlink in the collection
  repo when publication is requested.
- Commit identity: the GitHub noreply address. This repo is public, so
  keep private paths, hosts and IDs out of commits.

## Knowledge

Read `okf/index.md` for architecture, commands and design decisions.
Update notes in place; do not create `log.md`.
