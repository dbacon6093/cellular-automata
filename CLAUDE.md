# Instructions for Claude

Cellular Automata Playground: a hobby project, shared with friends.

## Start of a session
1. Read `NOTES.md` for current status, ideas and past decisions.
2. Treat `index.html` in this repo as the source of truth.

## End of a session
Update `NOTES.md`: add a dated log line, and keep Status and Ideas current. Update `README.md` if features changed.

## Code
- One self-contained file, `index.html`. No build step and no framework.
- Changes must work on phones (touch) as well as wide screens.
- Rule changes should keep working mid-run.
- Keep the order of the rule lists: saved page state stores the index.
- Favorites and settings live in `localStorage` (`ca-favorites-v1`, `ca-prefs-v1`). Don't break existing saved data.
- The GoatCounter visit-counter script sits at the end of the file. Keep it.
- After editing, syntax-check the script (for example `node --check` on the extracted block) and say what was not tried on a real device.

## Public repo
No personal details in code, notes or commit messages.
