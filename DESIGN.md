---
name: Paced
description: A calm to-do list laid out like Google Tasks, with a Today tab for the timeline.
colors:
  page: "#FFFFFF"
  page-night: "#131314"
  sheet: "#FFFFFF"
  sheet-night: "#1E1F20"
  shade: "#F1F3F4"
  shade-night: "#2A2B2D"
  ink: "#1F1F1F"
  ink-night: "#E3E3E3"
  muted: "#5F6368"
  muted-night: "#A8ABB0"
  rule: "#E3E5E8"
  rule-night: "#303134"
  pencil: "#8A8F99"
  pencil-night: "#7F8490"
  margin: "#E7A9BC"
  margin-night: "#5A3343"
  now: "#F6DF3F"
  now-night: "#F1DF63"
  hl-pink: "#F28DB1"
  hl-pink-night: "#EE9CB9"
  hl-green: "#7FD69A"
  hl-green-night: "#93DDA9"
  hl-blue: "#7DBEF0"
  hl-blue-night: "#8CC8F2"
  hl-violet: "#B49CF0"
  hl-violet-night: "#B9A6F2"
  hl-orange: "#F5AE6B"
  hl-orange-night: "#F2B27A"
  zone: "#1D7650"
  zone-night: "#6FD3A2"
  zone-soft: "#D8EFE3"
  zone-soft-night: "#163126"
  warn: "#8A5300"
  warn-night: "#E9AC4F"
  warn-soft: "#FAEDD5"
  warn-soft-night: "#382A13"
  stop: "#B53A27"
  stop-night: "#F18A75"
  stop-soft: "#F8E1DB"
  stop-soft-night: "#3B1E19"
typography:
  display:
    fontFamily: "Plus Jakarta Sans, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "clamp(28px, 7vw, 34px)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.015em"
  headline:
    fontFamily: "Plus Jakarta Sans, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "22px"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Plus Jakarta Sans, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "17px"
    fontWeight: 500
    lineHeight: 1.3
  body:
    fontFamily: "Plus Jakarta Sans, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "Plus Jakarta Sans, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "14px"
    fontWeight: 600
    lineHeight: 1.3
  figure:
    fontFamily: "Plus Jakarta Sans, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "13px"
    fontWeight: 500
    lineHeight: 1
    fontFeature: "tnum"
  timer:
    fontFamily: "Plus Jakarta Sans, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "clamp(64px, 19vw, 100px)"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "-0.04em"
    fontFeature: "tnum"
rounded:
  block: "4px"
  box: "10px"
  panel: "12px"
  float: "14px"
  sheet: "22px"
  pill: "999px"
  stroke: "4px 12px 5px 14px / 9px 5px 12px 6px"
spacing:
  gutter: "16px"
  row: "11px"
  gap: "8px"
  column: "632px"
components:
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.sheet}"
    rounded: "{rounded.pill}"
    padding: "10px 18px"
  button-plain:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "8px 10px"
  button-plain-hover:
    backgroundColor: "{colors.shade}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "8px 14px"
  play-button:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    size: "40px"
  play-button-hover:
    backgroundColor: "{colors.shade}"
    textColor: "{colors.ink}"
  task-row:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.title}"
    padding: "11px 6px"
  add-line:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.box}"
    padding: "12px 6px"
  text-input:
    backgroundColor: "{colors.page}"
    textColor: "{colors.ink}"
    rounded: "{rounded.box}"
    padding: "11px 12px"
  chip:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "10px 16px"
  plan-block:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.block}"
  worked-stroke:
    backgroundColor: "{colors.hl-pink}"
    textColor: "{colors.ink}"
    rounded: "{rounded.stroke}"
  now-stroke:
    backgroundColor: "{colors.now}"
    textColor: "#16181D"
    rounded: "{rounded.stroke}"
  running-bar:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.page}"
    rounded: "{rounded.float}"
    padding: "9px 9px 9px 16px"
  sheet:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sheet}"
    padding: "24px 26px"
---

# Design System: Paced

## Overview

**Creative North Star: "A calm list, like Google Tasks"**

Paced looks and behaves like Google Tasks, with its own font and colour. The owner found the earlier "highlighted notebook" look (yellow highlighter, pink margin, pencil outlines, mono numbers) confusing, and asked for Google Tasks' layout on 2026-11-30.

Three tabs sit under the wordmark: **My tasks** (only the list, in your own order), **Today** (Next up, the timeline, and tasks to add to it) and **History** (one week at a time). Settings is the one icon on the right. Clicking a task opens it right where it is in the list, so editing never covers the page.

On 2026-11-30 the owner said the app had "a lot of small random UI issues" and didn't look professional. The polish pass that followed set the scales below and cut every toast that didn't offer Undo.

**Key Characteristics:**
- Rows with a rounded-square checkbox, the name, one small grey line with date chips, and a quiet ▶.
- Each task is its own white card (1px line, 10px corners, 8px apart) on the warm grey page. The task being edited gets an accent outline.
- One accent colour (blue by default, chosen in Settings) for the add row, ticks, the active tab, primary buttons and the now line.
- Plus Jakarta Sans for everything, clocks bold with tabular figures. Warm grays (page #F3F1EC) and Paced's own deep teal (#0F766E), with a solid deep-teal rail. Light only: dark mode was removed on 2026-12-02 at the owner's request.
- One centered column, never side-by-side panes.

## Scales

- **Type:** `--fs-xs` 12, `--fs-sm` 14, `--fs-md` 16, `--fs-lg` 20, `--fs-xl` 28, plus the timer clock. No other sizes.
- **Corners:** `--r-sm` 6 (blocks, small), `--r-md` 10 (cards, inputs, rows), `--r-lg` 16 (sheets, menus), 10px for buttons and sidebar rows, pill (999px) for chips and segmented controls, 6px squares for checkboxes, circle for icon buttons and ▶.
- **Buttons:** four kinds only. `primary` (filled accent), `tonal` (accent-soft fill, accent text; the default), `text` (accent text), and round `icon-btn`. Heights 36px, or 48px (`big`) on the timer. `danger` is red text.
- **Segmented control:** a soft pill track with the chosen option raised in white (Settings' Theme, the timeline's Tasks/Breaks).
- **Cards** (Next up, stats, panels, the open task) have a 1px hairline, not a shadow. Only floating layers (sheets, menus, the open task's lift while dragging, the running bar) cast shadows.

## Colors

Neutral page and ink with one accent. Every colour has a light and night value; night keys end in `-night`.

### Accent (user setting)
Settings offers an accent (`COLORS` map, default **Teal**). Since 2026-12-02 there are five calm, deep tones that sit well on the warm page: Teal #0F766E, Forest #2F6A45, Ocean #1E5E8A, Slate #3F5562 and Ink #26292B. The owner disliked the old purple, pink and orange. Saved old choices map Blue to Ocean and Graphite to Slate; the rest fall back to Teal (`OLD_COLORS`). Each color sets `--accent`, `--accent-ink`, `--accent-soft` and `--rail` (the accent 64% into #0A1112) through an injected style after the page's own. It colours the add row's plus and placeholder, ticked checkboxes, the selected tab, links, primary buttons, planned timeline blocks (soft fill with an accent edge) and the now line.

### State
- **Zone Green** (`zone`, `zone-soft`): breaks on the timeline, the running bar's dot, the status dot on the timer.
- **Soft Amber** (`warn`, `warn-soft`): running over, things that don't fit today, and a break that's due. Text, edges or a pale fill only.
- **Stop Red** (`stop`, `stop-soft`): errors and destructive actions only. Never for running over or breaks.

### Neutral
- **Page**: the background. **Sheet**: the task being edited, menus, sheets, panels. **Shade**: hover fills, counts, past time on the timeline. **Muted**: grey lines, hints, hour labels. **Rule**: hairlines between rows and around the timeline. **Pencil**: empty checkbox rings, grip dots.

The `now`, `hl-*` and `margin` tokens in the front matter are left from the notebook look and aren't used on the main screens.

### Named Rules
**The Calm Overtime Rule.** Running over is soft amber text, edge or pale fill. Never red, never bold "X over".

## Typography

**Font:** Plus Jakarta Sans (with system-ui) for every word and number; clocks use tabular figures. On 2026-11-30 a tester said the UI "looks cursed", so the quirky Atkinson Hyperlegible font and the warm cream-on-blue colours were replaced with Inter and neutral grays.

### Hierarchy
- **Display** (700, clamp(28px, 7vw, 34px)): page titles such as History.
- **Headline** (700, 20 to 24px): Timeline, Not on today yet, sheet titles, empty states.
- **Title** (500, 16px, 1.35): task names, clamped to three lines. 600, 18px in the editor.
- **Body** (400, 16px): running text.
- **Meta** (13px muted, tabular figures): the grey line under a task. Date chips are 12px 600.
- **Timer** (Mono 500, clamp(64px, 19vw, 100px)).

## Layout

One centered column, max-width 632px (792px from 1400px). Header: the logo (a rounded accent tile with a white ring three-quarters closed around a dot, like a steady timer; also the tab icon. It replaced a check-in-a-circle that looked too much like Google Tasks) and wordmark on the left, Settings on the right, then the **My tasks | Today | History** tabs with an accent underline on the selected one. A visually hidden h1 names each view for screen readers.

My tasks: Add a task row, the list, then **Templates (n)** and **Completed (n)** fold buttons. Today: Next up card, the timeline, then **Not on today yet**, whose rows have a grip and a **+** to add them after what's planned.

Sheets rise from the bottom on phones and float centered from 700px. The running bar is fixed at the bottom. The timer screen takes the whole screen in a 560px column.

### Computer screens
From 1000px wide, a fixed 256px navigation sidebar sits on the left (logo, Tasks / Today / History, Lists with counts, New list, Settings at the bottom), on the solid rail color with white text, rows 40px tall with 10px corners, the chosen one a 15% white fill. The content column beside it is 760px (880px from 1500px), centered in the space left. The top header and list chips are hidden there; each page gets a 28px title instead. The running bar, select bar and toast center under the content. The owner asked for this on 2026-11-30 because the empty space either side of the narrow column felt wrong. It's navigation only, still one content column.

### Identity (2026-11-30)
The owner said the app looked too much like Google Tasks. The structure stays, but Paced gets its own identity: deep teal instead of Google blue (blue is still a choice in Settings), Plus Jakarta Sans instead of Inter, and the logo's pace ring as a signature. It appears in two places (a third, a day line above the list, was tried and removed): the **today ring** (worked today out of worked plus planned, in the sidebar or the phone header), and a thin **progress ring** around a timed task's ▶ (by step minutes).

On 2026-12-01 the owner said it still looked like Google Tasks, and chose a bolder look on the same layout:
- **The rail:** the sidebar on computers and the header band on phones are a solid deep color (`--rail`, the accent mixed toward near-black) with white text and a light accent (`--rail-hi`) for the chosen tab, ring and New list. It follows the color chosen in Settings.
- **A warm grey page** with each task as its own white card, not one box with hairlines.
- **Rounded-square checkboxes** and 10px buttons in place of Google's circles and pills.
- **The running timer** (2026-12-01, the owner found it plain): the top of the screen is a full-width band in the rail color, holding the back button, task and step names, the clock in white inside a big pace ring (300px on phones, 360px on computers; fills with the step's time, soft amber past the plan), and Done (white) and Pause (translucent). Questions, steps and notes follow on the warm page below. The break screen and the between-steps screen stay on the page.

### Day dashboard (2026-12-02)
The owner said the app still looked like a boring Google Tasks clone, the biggest UI issue. They chose to turn the Tasks page into a day dashboard, changing its shape, not just its colors:
- **The day header** (`dayHeroHTML`) sits at the top of Tasks, in the rail color. On a computer it's a 16px-cornered card with a soft teal shadow. On phones it grows out of the teal header band with rounded bottom corners.
  - It shows the date ("Wednesday, December 2") and a big line: "**1h 15m** of 3h" with "worked today", or "**45m** planned", or "A fresh day".
  - A 72px pace ring on the right opens Today.
  - Under them, one translucent row holds the thing to do now, in this order: what's running (Open timer), a break in progress, a planned start that slipped by (Later / Start), the break suggestion, then Next up (Start).
  - This replaces the separate nudge cards and the small today rings in the sidebar and phone header.
- **Groups:** tasks fall under **Today** (due or planned today, overdue, or running), **This week** (within 6 days), **Later**, and **No date**. Each heading is small uppercase in the accent color, with a count and the minutes left on the right. Headings are skipped when everything falls in one group. Dragging and Alt+arrows move a task within its group (`groupSlot`).
- **Time bars:** a timed task with minutes shows a 6px bar before its length. The bar grows with the minutes (up to 90 min, then full 120px) and fills as steps get done.

### Task editor (2026-12-02)
The owner found editing a task confusing. A row of mixed chips (list select, due pill, time select, ✕, a big dashed Add a step box, Time this task) became clear labeled rows:
- The name, then **Add details** as quiet text (it only gets a box on hover or focus).
- A block of rows divided by hairlines, each one an icon, a muted label in a 92px column (74px on phones), then the value:
  - **List** (only if you have lists)
  - **Due**: the date, any-time select and ✕, or "Add a due date" in accent
  - **Work on it**: the day, or "Pick a day" (timed tasks only)
  - **Length** (stopwatch icon, one-step timed tasks)
  - **Timer**: "Off" with Time this task, or "On · about 20 min left" with Turn off
- A small uppercase **Steps** label with "1 of 3 done", the steps, and a plain "+ Add a step" row.
- A footer above a hairline: a red **Delete** text button on the left, then **Start** (outlined) and **Done** (filled) on the right.

List chips on phones now share one shape: 34px pills, the chosen one filled with the accent, New list a dashed pill (just a + under 480px). Select and ⋯ are plain text buttons.

### Nudges (2026-12-01)
For using Paced as a to-do list, where the timer gets forgotten. All inline and quiet, never popups:
- **Time to start** (Tasks page, above the add box): when the first task on today's plan reached its start time within the last hour and nothing is running. "Essay was planned for 10:15", the step and minutes, **Later** (15 min) and **Start**. A card with a 4px accent left edge.
- **About how long did it take?** When a timed task is ticked off and the timer never recorded any of it, the "Task completed" toast asks instead, with chips around the planned minutes (the planned one filled). A pick logs a `done` event with `told: true, rough: true`, which counts toward pace, worked time and the today ring. Ignoring it (12 s) or ✕ logs nothing; Undo still works.
- **Break suggestion** (same spot): 3+ things ticked off in the last hour, the first 55+ minutes ago, no break since. **Take a break** starts a 5-minute break that, when over, returns you to your list (`brk.free`), no "pick what's next" clock. **Not now** waits an hour.

### History (2026-12-01)
The week's name with its dates under it ("This week", "Nov 30 – Dec 6") and ← → on the right. Then one card split in three: **Focused** (short form, "3h 15m"), **Tasks done**, and pace as a number over plain words ("25%" / "slower than you guessed", "On time", or "—" until a few steps are timed). Then the Focus time card: today's day label bold in your color, days still to come faded, and a "Show as a table" link with a small chevron. Past sessions sit in one card with hairlines, under muted day headings. Empty states are dashed boxes. All cards use 1px lines.

### First-open tour (2026-12-01)
The owner wanted the "Here's how Paced works" card gone and a step-by-step guide instead, like a new app gives. Someone new with an empty list gets a six-step tour once (`TOUR`, `renderTour`, `meta.tourSeen`): a welcome card in the middle, then a spotlight (the page dimmed, a white and accent ring around the real control) with a small card beside or under it, for the add box (adding, then minutes, ▶ and steps), Today, lists and Settings. It points at the sidebar on computers and at the header tabs and list chips on phones. The page dims at 58%; the card has a small arrow on its edge pointing at the lit control (beside it for sidebar rows, under or over it otherwise, lined up with the left edge of wide things like the add box), and progress dots instead of "2 of 6". The welcome card is centered with the logo. Next, Back, Skip; arrow keys and Escape work, and the keyboard stays in the card. Settings → Help → Tour replays it. The empty list now just says "No tasks yet. Add one above."

### Sign-in screen (2026-12-01)
No sidebar, so it centers in the whole window (`body.auth-screen`). A full-width rail band holds the white logo, the title and one line under it; a single 440px card with the fields overlaps the band's bottom edge; the links to create an account or continue without one sit centered under it.

### Renaming and deleting lists
One way, everywhere (2026-12-01, the owner wanted it consistent): the **⋯ menu**, with Rename list and Delete list. On a computer there's a ⋯ by the list's title and one on each list in the sidebar (shown on hover and on the chosen list; right-click opens it too); on a phone, the ⋯ beside the list chips. Rename opens the field where that ⋯ is: the title, the sidebar row, or the chip. The field opens with the cursor after the name, a calm 1px accent edge and soft glow on the page, or a light inset ring on the teal sidebar. Enter or clicking away saves, Escape cancels. No pencil, no click-the-name, no Delete beside the field. Under the title, a muted count ("2 tasks"). Deleting takes the list's tasks with it and always offers Undo; deleting a list you're not on keeps you where you are.

### Add a task (the main element)
The owner said on 2026-11-30 that Add a task should clearly be the main thing on the screen. It is an outlined box: sheet fill, 1.5px rule border, 10px corners, about 54px tall, with a filled 32px accent **+** button on the left that submits (or focuses the box when empty), and the placeholder "Add a task" in muted text. Hover tints the border, focus turns it accent with a soft ring. It's focused when My tasks opens on a computer. The hint under it shows what was understood. "Do all quick tasks" is a small right-aligned text button below it, so nothing competes with the box.

### Task row (signature)
- **Checkbox:** 20px pencil rounded square; hover shows the check in accent; ticked fills with accent and moves the task to Completed.
- **Body:** a button that opens the editor. Name, then the grey line: time left and steps joined with " · ", then date chips (calendar icon, hairline pill) for the planned day and due date.
- **Actions:** a chevron for tasks with steps (shows them indented with small round checkboxes), and ▶ in muted grey that turns accent on row hover.

### Editor (in place)
The row grows into a card: the name as a textarea, a summary line, chips for **Add a due date** and **Plan when to work on it** (calendar opens under them), minutes for a one-step task, steps as subtasks with quiet minute fields, an **Add a step** row, the checklist switch, then delete, **Done** and **Start**. Escape, Done or a click outside closes it and keeps what was typed.

### Plain and timed rows
A plain task (no minutes, nothing recorded) has no ▶ and no minutes anywhere: checkbox, name, details snippet, grey line, steps. A timed task adds ▶ and minutes. Steps always show indented under their task.

### List chips
Pill chips above the add box (`My tasks 4`, `School 2`), the chosen one in accent-soft. **+ New list** is a text button that turns into an inline pill input. The chosen list's ⋯ menu (Rename, Delete) uses the shared menu style. Select sits at the right of the same row.

### Selection bar
A sheet-coloured floating bar at the bottom (16px corners, hairline and lift) with the count and text buttons with icons: Due date and Move to open menus upward, then Complete, Delete (red text) and ✕. Below 520px the buttons show icons only. Selected rows get an accent-soft fill and square checkboxes.

### Picking several (2026-12-02, from the opsecdemon777/paced fork)
Four ways in, all landing in the same selection mode and bar: **Select**, Shift-click a task, drag a box across the empty page beside your tasks (mouse only; a 1px accent outline with a 12% accent fill, Shift-drag adds to what's picked), or on a phone hold a task and let go without moving (hold and move still reorders). The box stays pinned to the tasks while the day header folds away. Esc cancels a box.

### Undo and redo (2026-12-02, from the opsecdemon777/paced fork)
Ctrl+Z (⌘Z) undoes the last change to tasks, notes, lists, plans, templates and settings; Ctrl+Y or Ctrl+Shift+Z redoes it. Inside a text box they stay the box's own. One click is one undo, and typing into one thing within about a second is one undo. Changes Paced makes by itself (the timer) aren't undone, and drop older undos for that task. The toast says "Undone · Redo". Settings, Help lists both shortcuts. The toast Undo buttons stay as they were.

Not taken from the fork: side-by-side lists, the pop-out list, a separate Study mode, user-made groups and docked notes (they clash with one column, no popups, plain/timed tasks and the date groups).

### Completed and Templates
Fold buttons with a chevron at the end of the list. Completed rows have a filled check (press to put back) and a struck-through name; opening one shows Save as template, Put back and Delete for good.

### Today's plan
Replaced the horizontal timeline on 2026-11-30, which the owner found confusing and out of place. It's a card of rows like the task list: a 72px start-time column (tabular, muted; "Now" in accent on the running row, which gets an accent-soft fill), the name with a muted length line, then ▶ and ×. Breaks are green with a cup icon and can't be dragged. Tasks reorder by drag with the same compact tag and blue drop line as the task list. Header: "Today's plan", a muted summary, an outlined Add a break button and a ⋯ menu.

### Settings
Four groups (Appearance, Timer, Tasks, Account), each a list of rows: a label and one short muted line on the left, the control on the right (segmented control, swatches, switch, select or a tonal button).

### History
A week navigator, three stat cards (time focused, tasks done, how steps compared with guesses), one focus-by-day chart, then past sessions and notes as hairline rows.

### Timer screen
Top bar: "← My tasks", then icons for a note, Pop out and **⋯**. The task's name sits small above the step name when they differ. The menu holds Skip this step, Split into two steps, Take a break, I worked before this, Way of working and Stop working. The hero is the step name, "Step n of m" when there are several, the clock, one plan line, a thin bar, **Done** and **Pause**, and one quiet status line with a coloured dot. A break card appears only when a break is due.

### Running bar
Fixed at the bottom, ink fill, a small round dot, title, mono time, Open and Stop.

## Do's and Don'ts

### Do:
- **Do** keep My tasks to the list alone; planning lives on Today.
- **Do** edit tasks in place; use sheets only for new tasks, settings and over the timer.
- **Do** route every accent use through `--accent`.
- **Do** put rarely used timer actions under ⋯ rather than on the screen.

### Don't:
- **Don't** bring back highlighter strokes, the yellow running mark, pencil outlines or the margin line.
- **Don't** use mono for anything but clocks.
- **Don't** show running over or a due break in red.
- **Don't** split the page into side-by-side panes.
- **Don't** add a font size, corner radius or button style outside the scales.
- **Don't** show a toast that only repeats what the screen already shows.
