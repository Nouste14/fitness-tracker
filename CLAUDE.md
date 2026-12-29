# Nour Fitness — working notes

Single-file PWA: everything lives in `index.html` (CSS, markup, JS), plus `zxing.min.js` (@zxing/library 0.21.3 UMD, lazy-loaded by the barcode scanner). `sw.js` is network-first for HTML; `.github/workflows/deploy.yml` (GitHub Pages, the only host: Netlify is blocked in Egypt) bumps `const VERSION` in `sw.js` on deploy.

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
- `startSession` never silently replaces a session in progress, including one only in storage after the app was closed (`draftHasWork`: asks Resume or Discard). Boot reopens a draft with work less than 12 h old, and the Log tab restores one instead of showing the picker. Cloud saves are debounced 500 ms and flushed on `visibilitychange`/`pagehide`.

## Exercise library
- `LIB` maps each exercise to `[group, pattern, eq, aliases]`. The swap picker ranks by same equipment, then same pattern, then `RELATED` patterns, then usage.
- `getEq` order: `equipCfg` → `EQ_DEF` → `PROG` eq → `LIB` / custom eq → `guessEq`.
- Leave `eq` blank for names that already have history. A non-blank value changes `getEq`, and with it historical volume and e1RM. `freezeHistoryEq()` (one-time, `nf4_eqfreeze`) pins the old guess into `equipCfg` for logged names whose LIB eq differs. `guessEq` checks barbell before the generic `press` rule.
- `FAMILY` groups machine variants of one movement (cable / pin stack / plate-loaded / DB...). Each variant is its own exercise name with its own history; the logger card shows them as chips (`varRow`) and switching goes through `doSwap`, so logged sets are split or relabelled, never lost. Same-family swaps keep the rep target.
- Custom exercises live in `nf4_custom` (`customEx`) and travel in backups as `x`.

## Program, fuel, coach
- The half-marathon block is gone. Old run sessions (`rune`/`runq`/`runl`/`tt5`, `s.run`) stay in storage and history, read-only (`OLD_RUNS`).
- 5 lift days: `WEEKMAP` Mon/Tue/Wed/Fri/Sat, rotation `CYCLE` push → pull → legs → upper → lower, driven by what was last logged. After a 3-week break, or after Plan → Sessions → Restart (`nf4_cycstart`), it starts again at Push.
- Fuel lives in `nf4_fuel` (`fuel[date]={burn, it:[{k,p,t,at}]}`), targets in `nf4_profile` (`prof`, defaults `PROF_DEF`). Calorie target = 7-day average Fitbit burn + surplus; protein = bodyweight × g/kg. Fitbit burn is typed in: the Fitbit Web API was shut off on 2 Nov 2026 and the Google Health API needs a Google Cloud project with restricted scopes.
- The day rolls over when Nour sleeps (about 3:40 AM), not at midnight: `today()` returns the previous date before 5 AM, and until 10 AM if food was logged < 4 h ago and nothing is on the new date. Use `today()`, `todayD()`, `dayOff()` and `nowH()`, never a bare `new Date()`, for anything about "today". Fitbit burn stays per calendar day.
- Water: `nf4_water` (`water[date]=ml`, backup key `w`), one tap = `GLASS` 250 ml toward `WATER_GOAL` 3 L (Today quick action, Food page − / + glass, undo toast). Not strict tracking; creatine needs no extra water.
- `coachItems()` builds the Today coach card; `checkinText()` is the weekly summary (also copyable for the Claude chat).
- Daily review in the app: `autoReview()` on boot runs `runReview` once a day (first open) via `sample.json(REVIEW_PROMPT + reviewInput())`; stored in `nf4_review` `{date,verdict,actions,fixes,seen}` and shown as the top coach item until read (`reviewSheet`). Coach sheet has a Daily review button.
- Workout analysis: `finishLift` → `runPlan(sess)` sends `PLAN_PROMPT + planInput(sess)` (the session, the last 3 of that type, 14-day sets by muscle × equipment, the template with `altsFor()` candidates). Result in `nf4_plan[type]` `{from,summary,gaps,targets,swaps:[{from,to,why}],seen}`; shown in the finish summary (`planBlock`), as a coach item (`planSheetFor`), and applied by `startSession` → `planEx()` only while `from` is still the latest session of that type. Swaps are validated against `altsFor()` so they only ever pick an existing name (own history; old sessions untouched).

## Stats (Progress → Stats)
- Organised by muscle, inline SVG only (Chart.js is gone). `muscleStats()` → headline, front/back body map (`bodyFig`, `BODY_F`/`BODY_B` half shapes mirrored), one row per muscle; tap opens `muscleSheet(g)` with weekly sets and every lift's line drawn at once. Never bring back a pick-an-exercise dropdown.
- A lift is only compared with itself (`liftChange`: best of first 2 vs last 2 sessions in the range `nf4_strange`, days, 0 = all). A muscle's number is the median of its lifts; jumps of +50% / −40% or more are shown but not counted (`odd`: machine or logging change). No sets for 14 days = "Not trained lately".
- Its CSS classes use the prefixes `mz-`, `mq-`, `mb-`, `mk-` (`st-` belongs to the logger).

- Strength targets top the Stats page (`sgSection`, `sgSheet`): `prof.goals.lifts` `[[name,weight,reps]]` with `from`/`by`, compared in e1RM. The bar is now/target, the tick is today's pace, the sheet shows history plus the monthly path and next step. The numbers live only in the private profile. CSS prefix `sg-`.

- Body scans: `nf4_scans` (`scans`, backup key `bs`), every `BS_MONTHS` = 2 months. `bsSheet` shows the latest with changes since the previous one, `bsForm`/`bsPhotos` add one (Claude reads the screens, Nour confirms), `bsDue()` drives the coach reminder. The sheet also draws what the weight is made of (`bsMake`), healthy-range gauges (`BS_R`) and progress to targets kept in `prof.goals` `{by,t:{key:[from,to]}}` (`bsGoals`); `prof.born` is `YYYY-MM`. Health data stays in the owner-only db: never put scan values in the public page or the repo.

- Goal is a lean gain, not a bulk (Nour, 29 Dec 2026): `PROF_DEF` +150 kcal, +0.15 kg/week. The coach judges the weight trend against `gainLo()`/`gainHi()` and the waist (`waists()`, `waistTrend()`, typed in the Weigh in sheet every 2 weeks) at +1 cm a month.

## Data compatibility
- `RENAMED` / `applyRenames()` moves history to a better exercise name on every load and restore ("Smith Machine Squat" was the Matrix Perfect Squat). A real Smith squat is `Squat (Smith Machine)`: never reuse an old name.
- Storage keys are `nf4_*`. The backup format is v4 (`{app,v:4,fmt:'gz',d}`), and the payload adds `x` (custom exercises), `f` (fuel) and `pf` (profile). Old backups still import.
- Before shipping, check that historical `sessionVol` and `bestE1` are unchanged against a real backup.

## Claude artifact hosting
- The app also runs as a private Claude artifact (NourFit). There `window.claude` exists: storage goes through the `MEM` cache (`ld`/`sv`/`del`), hydrated by `cloudBoot()` from db doc `store/state` (`{v:1,gz,at,sessions}`) and written back by the debounced `cloudFlush()`. localStorage is only a mirror. On GitHub Pages there is no `window.claude` and everything stays local.
- The artifact sandbox blocks `alert`/`confirm`/`prompt`, service workers, `<a download>` and Web Share. Use `ask(msg, ok, {danger,input,cancel})` for dialogs; `exportData` uses the `downloads` capability inside Claude.
- Photo calories ("Snap your food"): `snapOpen` sheet with an optional note (`snapNote`, sent as the hint; "No photo" runs `snapText` on the note alone) → `snapFood` → `shrinkImg` → `sample.json` with the image (`SNAP_PROMPT`, Egypt-aware) → `snapDraw` (portion 0.5–2×, correction re-check; Claude can return a `question` when unsure, shown as "Claude asks") → `snapLog`. The button only shows when `window.claude.use` exists.
- Design v3: graphite, orange `--hot` accent (Nour dislikes the old lime green) (text on it uses `--on-hot`), `--alert` for delete/danger, Barlow Condensed display type.
- Layout v4: no boxed cards (`.band`/`.blk` are flat, split by a hairline). Today must fit one phone screen: hero + Start, three dials (`dial()`), quick actions (`.qas`), the top coach item (rest in `coachSheet()`), `weekStrip()`. Forms live in sheets (`fuelSheet`, `sessionSheet`, `planSheet`), not inline. `fuelOpen` tracks an open fuel sheet so `renderFuel` can refresh it.
- Food page (`p-food`, `renderFoodPage`): day switcher (`foodDay`, null = today; `logDay()` is where addFood/delFood write, so past days can be filled in), calorie dial, Snap meal, Scan pack, Add, that day's list, 7-day bars (tap to open a day). No chip rows on the page: saved foods (`myFoods`), recent and `FOODS` live in one searchable list in the Add sheet (`pickList`/`drawPick`). Nav is Today · Log · Food · Progress · Plan; Progress = History and Stats behind a `.seg2` switch (`go('stats')` lights the Progress tab).
- Scan pack: `scanPack` tries `BarcodeDetector` (Android) and matches `myFoods` by code with no Claude call; otherwise `sample.json(PACK_PROMPT)` reads the barcode/label/product. The result sheet works on the whole pack (`kcal × servings_per_pack`) split into `pieces`; steppers set pieces in pack and pieces eaten (`scanQty`, halves below 1). Logged packs are saved per piece to `myFoods` (`nf4_foods`, backup key `mf`, `m` = pieces). In-store weight barcodes (EAN-13 starting with 2) match on their first 7 digits (`codeKey`), because the rest is the price.
- Live scanner: `scanStart` → `liveScan` (getUserMedia, artifact `camera` capability) decodes frames with `decodeCanvas` (BarcodeDetector, else ZXing) → `gotCode` (My foods → Open Food Facts `offLookup` → photo the label). The Claude phone apps refuse live camera: that sets `nf_camno` in localStorage and later taps go straight to the photo picker, whose image is decoded locally first (`decodeBlob`).
