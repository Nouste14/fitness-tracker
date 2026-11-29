# Nour Fitness — working notes

Single-file PWA: everything lives in `index.html` (CSS, markup, JS). `sw.js` is network-first for HTML; `build.sh` / `deploy.yml` bump `const VERSION` in `sw.js` on deploy.

## Layout shell
- `html`/`body` are `position:fixed; overflow:hidden`. Only `#app` scrolls. The document must never scroll: iOS standalone mode strands `position:fixed` bars mid-screen after the keyboard closes. Use `scrollTopApp()` / `SC()`, never `window.scrollTo`.
- `.nav` is in normal flex flow at the bottom of `body`, not fixed.
- `body` height comes from `--appH`, set by `fitShell()`. iOS 26 standalone reports a viewport shorter than the screen, so in standalone the screen height is used. `.sb`, `.rest`, `.toast` and `.sheet` are `position:absolute` inside `body`, never `fixed`, so they follow the shell.
- `html.kb` is toggled by the focus watcher in boot. It hides `.nav` and `.sb`, and moves the rest pill and toasts to the top while a field has focus.

## Logger state model
- `exList` is the single source of truth: `[{name, reps, note, ss?, sets:[{reps,weight,rpe,done,warmup}]}]`. The DOM is only drawn from it (`renderExercises` / `renderSets`), and inputs write back through `setV`. Never read values from the DOM, and never rebuild the DOM without state. That pattern is what used to wipe workouts on equipment change and swap.
- Every mutation calls `saveDraft()`, which writes the full state (`K.draft`, `v:2`). `restoreDraft()` also reads v1 drafts (`ex` + `data`).
- Destructive actions (delete set, remove exercise, swap, split) take `snapState()` first and pass `restoreState(snap)` to `toast(msg, undo)`.
- Swap with logged sets offers two choices: split (old exercise keeps the done sets and the new one gets the remaining sets) or relabel.
- `editId` puts the logger in edit mode for a saved lift (History → Edit sets). Finishing replaces that session in place and keeps its original duration.
- `startSession` never silently replaces a session in progress.

## Exercise library
- `LIB` maps each exercise to `[group, pattern, eq, aliases]`. The swap picker ranks by same equipment, then same pattern, then `RELATED` patterns, then usage.
- Leave `eq` blank for names that already have history. A non-blank value changes `getEq`, and with it historical volume and e1RM. `guessEq` checks barbell before the generic `press` rule.
- Custom exercises live in `nf4_custom` (`customEx`) and travel in backups as `x`.

## Data compatibility
- Storage keys are `nf4_*`. The backup format is v4 (`{app,v:4,fmt:'gz',d}`), and the payload adds `x` (custom exercises). Old backups still import.
- Before shipping, check that historical `sessionVol` and `bestE1` are unchanged against a real backup.
