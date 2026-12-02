# Paced: handoff notes (as of 2026-12-02)

Paste this file into a new Claude chat to pick up where the last one left off. It covers what Paced is, how it's built, what the owner has decided, and what's still open.

## What Paced is
A to-do list with a work timer that tells you when to take a break. It's a single-file web app.
- **Live site:** https://khaserlfuiaweo.github.io/paced/ (GitHub Pages from `main`)
- **Code:** everything is in `paced.html`: vanilla HTML, CSS and JS, with no build tools and no Node.
- **Build:** run `sh build-pages.sh` after every change. It writes `index.html`, the file Pages serves. Always commit both files.
- **Other files:**
  - `firebase-config.js` holds Firebase settings for accounts and sync.
  - `firestore.rules` holds the privacy rules.
  - `README.md` is the user guide.
  - `DESIGN.md` is the design system and the history of decisions. Read it first.
  - `PRODUCT.md` is the product intent.
- **Never commit** `.claude/launch.json` or `.impeccable/`.
- **Commits** go straight to `main`, then `git push`. The owner says "push it" when they want that.

## How the code is organised (`paced.html`)
- **State:** a `state` object. `render()` calls `renderMain`, `renderSide`, `renderMini`, `renderSelbar`, `renderFocus`, `renderDay` (hidden) and `renderTour`.
- **Events:** one delegated click handler switches on `data-act` values. Separate handlers cover `change`, `input`, `submit` and `keydown`.
- **Look:** CSS custom properties.
  - `--bg` is the warm page (#F3F1EC), `--surface` is white, `--accent` is the chosen color, and `--rail` is the deep band color.
  - The type scale is `--fs-xs` to `--fs-xl`, and corners are `--r-sm`, `--r-md` and `--r-lg`.
  - The font is Plus Jakarta Sans.
- **Colors:** `COLORS` holds Teal (default), Forest, Ocean, Slate and Ink. `applyLook()` injects the accent and rail variables. The page is light only.
- **Task model:** `id`, `title`, `steps[]` (each with `est` minutes, `done`, `actual`, `spent`), `due`, `dueAt`, `listId`, `order`, `notes`, `timed`, `archived`.
  - `isTimed(t)` is true if `t.timed`, or if any step has minutes or recorded time.
- **Lists:** `meta.lists`. Rename and delete happen only from a ⋯ menu.
- **Today's plan:** built by `layoutDay()` and `dayPlan()`, and drawn as a list by `planRowsHTML`. There's no calendar and no app connections.
- **Tasks page:** `homeHTML()` is laid out as:
  1. `dayHeroHTML()`: a teal day header with the date, "1h 15m of 3h", a pace ring, and what to do now with Start, or the planned-start or break nudges.
  2. `listBarHTML()`.
  3. The quick add box.
  4. `groupsHTML()`: Today, This week, Later, No date. Dragging and Alt+arrows stay inside a group via `groupSlot`.
  5. Rows from `taskHTML()`, with time bars.
- **Task editor:** `editorHTML()` draws labeled rows (List, Due, Work on it, Length, Timer), then Steps, then Delete / Start / Done. Each step has a "+ min" box.
- **Timer screen:** `runningHTML()` draws a teal band (`.fband`) with the clock inside a big pace ring (`dialHTML`).
- **Nudges:**
  - `startNudge()` and `breakNudge()` feed the day header.
  - `askHowLong()` asks "about how long did it take?" after a timed task is ticked off without the timer.
- **Tour:** `TOUR` and `renderTour()`. It's a six-step spotlight on first open, replayable from Settings, Help, Tour.
- **Sidebar:** shown at 1000px and wider (`body.wide`). On phones there's a teal header with tabs instead.

## Testing (built-in browser)
- Open `file:///…/Paced/index.html` in the browser pane. Each `navigate` gives a fresh tab with empty storage.
- Seed tasks by setting the quick-add input's value and calling `form.requestSubmit()`.
- Call `endTour()` if the tour pops up.
- Check both 1280×800 and mobile widths, look for console errors, and confirm `document.documentElement.scrollWidth` matches the viewport.

## What the owner wants (decisions so far)
- **Look:**
  - Not like Google Tasks, and not boring. It should have its own identity: the teal rail, the warm page, tasks as cards, square checkboxes, and the day dashboard.
  - When they ask for "more unique", change the shape and layout, not just the colors.
- **Layout:**
  - Phones get tabs (Tasks, Today, History). From 1000px there's a sidebar.
  - Always one content column, never side-by-side content.
- **Light mode only.** Dark mode was removed on 2026-12-02. No bright accents (purple, pink and orange were removed).
- **Consistency:** one way to do a thing. Lists are renamed and deleted only through ⋯, and the field opens where that ⋯ is. No pencils and no click-to-rename.
- **No popups or modal nags.** Nudges are inline and quiet.
- **Running over time** shows only a soft amber hint, never red and never a bold "X over".
- **Short tasks:**
  - Minutes are never required, and plain tasks have no timer.
  - Steps go after a colon, as in `essay 45m: outline, draft`.
  - Batching quick tasks is opt-in, through the "Do all quick tasks" button.
- **No connections to other apps.** Google Tasks import and Google Calendar were both removed at the owner's request. Don't suggest adding them back.
- **Core problem:** they use Paced as a to-do list, timers get forgotten and breaks don't get planned. Judge features by whether they get the timer used without demanding attention.
- **Copy:** plain, short wording. Check new text for anything confusing.
- **Testing:** the owner's browser is Zen (Firefox-based) and there's no Chrome. Test in the built-in browser.
- **Another fork:** a version at opsecdemon777.github.io/paced exists. Its plain tasks, lists, details, multi-select and due times were adopted. Its sign-in wall, side layout and popups were rejected.

## State right now
- The "+ min" box on every step was pushed in `445c8c3`.
- Next commit: ideas from the opsecdemon777/paced fork's branches (side-lists-undo and earlier). Ctrl+Z / Ctrl+Y undo and redo anything (the `Undo` object beside `saveTask`, fed by `Store.write`). Pick several tasks by dragging a box beside them (`boxPick`) or, on a phone, by holding a task and letting go (`rowDrag.held` in `dropRow`). Settings, Help names both. Tested at 1280×800 and on a Pixel 7 size.
- Rejected from that fork: side-by-side lists, the pop-out list, Study mode, user-made groups, docked notes.

## Open ideas and known issues
- The break screen and the between-steps screen haven't had the teal band treatment yet.
- Long lists of 30+ tasks haven't been tested with the new groups and cards.
- Templates and schedules haven't been checked for the ⋯-only rename rule.
- An untimed checklist row shows a guessed total, and quick taps don't train your pace (`noSpeed`).
- Open product questions: planning tomorrow's day the evening before, and carrying unfinished work over to the next day.
- The old horizontal timeline code (`renderDay`, `#day`) is still in the file but hidden. It could be deleted.
