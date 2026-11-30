---
name: Paced
description: A ruled notebook page where the time you really spend gets highlighted onto your day.
colors:
  page: "#F7F7F3"
  page-night: "#15181F"
  sheet: "#FFFFFF"
  sheet-night: "#1B1F28"
  shade: "#ECEDE8"
  shade-night: "#262B36"
  ink: "#1A1D24"
  ink-night: "#E7E4DA"
  muted: "#5B606C"
  muted-night: "#9A9DA6"
  rule: "#D5DDE8"
  rule-night: "#282E3A"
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
    fontFamily: "Atkinson Hyperlegible Next, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(28px, 7vw, 34px)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.015em"
  headline:
    fontFamily: "Atkinson Hyperlegible Next, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "22px"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Atkinson Hyperlegible Next, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "17px"
    fontWeight: 500
    lineHeight: 1.3
  body:
    fontFamily: "Atkinson Hyperlegible Next, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "Atkinson Hyperlegible Next, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "14px"
    fontWeight: 600
    lineHeight: 1.3
  figure:
    fontFamily: "Atkinson Hyperlegible Mono, ui-monospace, SF Mono, Menlo, Consolas, monospace"
    fontSize: "13px"
    fontWeight: 500
    lineHeight: 1
    fontFeature: "tnum"
  timer:
    fontFamily: "Atkinson Hyperlegible Mono, ui-monospace, SF Mono, Menlo, Consolas, monospace"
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
    backgroundColor: "{colors.ink}"
    textColor: "{colors.page}"
  task-row:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.title}"
    padding: "11px 6px"
  add-line:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "0"
    padding: "11px 2px"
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

**Creative North Star: "The Highlighted Notebook"**

Your day is a ruled notebook page, and the time you really spend gets highlighted onto it. At night the page is blue-black with faint rules and ink in soft paper white; by day it is white paper with blue rules. Rows sit on ruled lines, not on cards. A pink margin rule runs beside the column on wide screens. Plans are drawn in pencil (dashed graphite outlines drawn to exact scale), time actually worked is laid on in translucent highlighter with soft, uneven ends, and one yellow stroke marks whatever is running now.

The page is quiet and dense in the way a well-kept notebook is: one centered column, plain text buttons, figures in a monospace that lines up. Colour carries meaning, never decoration. Each task keeps one highlighter colour everywhere it appears, yellow is held back for the present moment, and running over earns only a soft amber, never red.

The previous floating-card, indigo-accent look was rejected by this world; Paced no longer leads with a coloured accent. The accent defaults to ink, and the person may choose a pen colour in Settings.

**Key Characteristics:**
- Ruled rows separated by 1px rules, no row cards.
- Pencil (dashed) for what is planned, highlighter (translucent, irregular stroke) for what was done.
- Yellow reserved for what is running now.
- One highlighter colour per task, the same in the list and on the timeline.
- Atkinson Hyperlegible Next for words, Atkinson Hyperlegible Mono for figures.
- One centered 600px column; Today strip above My tasks.

## Colors

A near-monochrome notebook (paper, ink, rules, pencil) with five highlighter colours and one yellow laid over it. Every colour has a light (paper) and night value; night keys end in `-night`.

### Primary
- **Ink** (`ink` / `ink-night`): text, the now line, primary buttons, and the default pen colour that drives the accent. The accent is ink unless the person picks another pen.
- **Running Yellow** (`now` / `now-night`): the stroke under whatever is running: the running block on the timeline, the running task's title in the list, the dot in the running bar, the wordmark's stroke, and text selection. Text on yellow is always the fixed near-black `#16181D` in both themes.

### Secondary
- **Highlighters** (`hl-pink`, `hl-green`, `hl-blue`, `hl-violet`, `hl-orange`, each with `-night`): worked time and tasks placed on today. A task's colour comes from a hash of its name (`hlOf()`), so a task is always the same colour. Applied at opacity `--hl-a` (0.45 paper, 0.38 night) via `color-mix`, never solid.

### Tertiary (state)
- **Zone Green** (`zone`, `zone-soft`): done checkmarks, breaks (dotted outline, filled when live), progress bars, the scheduled-slot strip.
- **Soft Amber** (`warn`, `warn-soft`): running over and guesses. Text and outlines only, or a pale fill. On the inverted running bar it switches to `--warn-on-ink` (`#E9AC4F` paper, `#8A5300` night) so it still reads.
- **Stop Red** (`stop`, `stop-soft`): errors, overdue due dates, and destructive actions only. Never for running over.

### Neutral
- **Page** (`page` / `page-night`): the body background; also the paper behind the timeline strip.
- **Sheet** (`sheet` / `sheet-night`): raised surfaces: sheets, menus, panels, the pop-out timer.
- **Shade** (`shade` / `shade-night`): quiet fills: default button, counts, calendar events on the timeline, hover.
- **Muted** (`muted` / `muted-night`): meta lines, hour labels, hints.
- **Rule** (`rule` / `rule-night`): row separators, strip borders, hour ticks. Blue on paper, near-invisible on night.
- **Pencil** (`pencil` / `pencil-night`): dashed plan outlines, checkbox strokes, the add line, scrollbars, link underlines.
- **Margin Pink** (`margin` / `margin-night`): the single fixed margin rule beside the column at 900px and up.

### Pen colours (user setting)
Settings offers a pen colour (`COLORS` map, default **Ink**): Ink, Blue, Teal, Purple, Pink, Orange, Graphite. Each sets `--accent`, `--accent-ink` and `--accent-soft` for light and dark through an injected style after the page's own. The accent colours focus rings, links, selected chips, primary buttons and the live step; it never replaces yellow, the highlighters, or the state colours.

### Named Rules
**The One Yellow Rule.** Yellow means "running now" and nothing else. If nothing is running, nothing on the page is yellow except the wordmark's stroke.

**The One Colour Per Task Rule.** A task's highlighter colour comes from `hlOf(title)` and is the same in every place it appears. Never assign highlighter colours by position or status.

**The Calm Overtime Rule.** Running over is soft amber text, outline or pale fill. Never red, never bold "X over".

## Typography

**Display Font:** Atkinson Hyperlegible Next (with system-ui)
**Body Font:** Atkinson Hyperlegible Next (with system-ui)
**Label/Mono Font:** Atkinson Hyperlegible Mono (with ui-monospace), loaded at 400/500/600

**Character:** One legible humanist family for every word, in bold for headings and medium for task names; its mono sibling for every figure that should line up like a ledger.

### Hierarchy
- **Display** (700, clamp(28px, 7vw, 34px), 1.1): page titles such as History.
- **Headline** (700, 20 to 24px, 1.2): the Today heading, sheet titles, empty-state titles, section heads.
- **Title** (500, 17px, 1.3): task names on ruled rows, clamped to three lines.
- **Body** (400, 16px, 1.45): running text; help copy capped near 52 to 56ch.
- **Label** (600 to 700, 13 to 15px): field labels, meta lines (14px muted), plain buttons. Sentence case, no tracking.
- **Figure** (Mono 500, 11 to 14px, tabular): task lengths, hour ruler labels, the now mark, the running bar time.
- **Timer** (Mono 500, clamp(64px, 19vw, 100px), -0.04em): the working screen's countdown.

### Named Rules
**The Ledger Figures Rule.** Lengths, clock times and counters are set in Atkinson Hyperlegible Mono or with `tabular-nums`, so columns of numbers align.

## Layout

One centered column: max-width 632px (600px content plus 16px gutters, honoring safe-area insets). Header row (wordmark plus plain Notes, History, Settings buttons), then the Today strip at full column width, then My tasks. At 1400px and up the column widens slightly so the timeline shows more of the day; it never splits into side-by-side panes.

Task rows are a three-part grid (checkbox, body, actions). From 700px the body becomes fixed columns: name, length (104px, right-aligned), when (min 150px, 32%). Below 480px the Notes and Settings words hide and their icons remain.

The Today strip is a ruled band: an hour ruler lane (20px) above one lane of blocks, scrolling horizontally, drawn to exact minute scale. Outside work hours the strip stays plain page; inside, the window is the written part.

Sheets rise from the bottom on phones and float centered from 700px. The running bar is fixed at the bottom, 600px max. The working screen takes the whole screen in a 560px column.

Rhythm: 8px gaps between controls, 11px vertical row padding, 22px under headings and between form groups.

### Named Rules
**The Ruled Line Rule.** Lists are rows on 1px `rule` lines (a top rule on the list, a bottom rule on each row), not cards with gaps.

**The Margin Rule.** At 900px and up a single 1px `margin` line is fixed 14px left of the column. One line only, never decorated.

## Elevation & Depth

The page itself is flat: rows, the Today strip and the add line sit directly on the paper with rules for structure. Depth appears only on things that float above the page: sheets over a scrim, the timeline's popover menu, the running bar, and drag ghosts. Panels on the History and working screens and the jot field still use the soft `--shadow`; that is the extent of shadow use.

### Shadow Vocabulary
- **Soft lift** (`0 1px 2px rgba(20,24,32,.06), 0 8px 24px rgba(20,24,32,.08)`; night `0 1px 2px rgba(0,0,0,.3), 0 8px 24px rgba(0,0,0,.3)`): panels and stats on History and the working screen, chart tooltips.
- **Menu** (`0 0 0 1px var(--line), 0 10px 32px rgba(20,24,28,.24)`): the Today popover.
- **Running bar** (`0 8px 28px rgba(0,0,0,.25)`): the fixed bottom bar.
- **Scrim** (`rgba(20,24,32,.4)`; night `rgba(0,0,0,.55)`): behind sheets.

### Named Rules
**The Flat Page Rule.** Nothing on the main page casts a shadow. Only layers that float over it (sheets, menus, the running bar) are lifted.

## Shapes

Three marks make the world: the **rule** (straight 1px line), the **pencil outline** (1.5px dashed `pencil`, dotted for guesses and breaks, corners 4px), and the **highlighter stroke**, an irregular elliptical radius (`4px 12px 5px 14px / 9px 5px 12px 6px`) that gives worked time, the running yellow and the wordmark's dash their soft, uneven ends. Controls are round: pill buttons and chips (999px), 40px circular play and icon buttons, 6px-rounded checkboxes. Inputs inside sheets use 10px; sheets 22px (top corners only on phones); floating bars and menus 14px. The add line has no box at all, just a 1.5px pencil underline.

## Components

### Buttons
Plain words first; colour only for the one primary action.
- **Shape:** pill (999px), 10px 18px, 600 weight, 15px. Small is 8px 14px, 14px.
- **Primary:** accent fill (ink by default) with accent-ink text.
- **Plain:** no fill, ink text; hover fills with shade. Used for header Notes, History, Settings.
- **Ghost:** transparent with a 55% pencil hairline; used for back ("My tasks").
- **Danger:** transparent, rule border, stop-red text.
- **Hover / Focus:** a faint inset wash on filled buttons; every control gets a 2px accent outline at 2px offset on `:focus-visible`.

### Links
Accent text, 600 weight, with a 1px pencil-tinted underline offset 3px that turns solid on hover.

### Task Row (signature)
- **Structure:** checkbox (20px, 1.5px pencil stroke, 6px corners; fills zone green when done), body, start button.
- **Name:** title type; when the task is on today it carries its highlighter behind the text with the stroke radius; the running task's name sits on solid yellow.
- **Meta:** length in mono, then when; fixed columns from 700px.
- **Start:** 40px circle, 1.5px pencil-tinted outline, play icon; hover inverts to an ink disc. While live it shows a small yellow stroke.

### Add Line
A writing line, not a box: borderless input with a 1.5px pencil underline that turns ink on focus, one Add button beside it, a muted hint below.

### Today Strip (signature)
Hour ruler in mono 11px muted with rule ticks; a 2px ink now line with a mono time label. Planned work is a pencil block (dashed outline over 70% page); breaks are dotted zone green; calendar events are shade fills; worked time is a highlighter stroke in the task's colour; the running stretch is solid yellow. Late plans turn their outline soft amber. Lifted or picked blocks get a 2px ink outline.

### Chips
Pill, rule border, sheet fill, 10px 16px, 600 weight. Hover and selected take the accent border and text; selected adds accent-soft fill.

### Inputs / Fields
Inside sheets: page fill, 1px rule border, 10px corners, 11px 12px. Focus: accent border plus a 1px accent ring, no glow. Errors are stop-red text below.

### Running Bar
Fixed at the bottom, inverted: ink fill, page-coloured text, 14px corners. A yellow stroke dot (pencil when paused or on a break), title, mono time, small page-filled buttons. Over time the dot turns `--warn-on-ink` amber.

### Sheets
Sheet fill, 22px corners, 24px 26px on wide screens; rise 28px with a fade over 0.22s ease-out. A pinned footer keeps Save in reach with a rule above it.

## Do's and Don'ts

### Do:
- **Do** separate rows with 1px `rule` lines and keep them flush on the page.
- **Do** draw planned time as a 1.5px dashed pencil outline at exact minute scale.
- **Do** lay worked time as a translucent highlighter (`--hl-a` opacity) with the `--stroke` radius, coloured by `hlOf(title)`.
- **Do** keep yellow (`now`) for the one thing running, with `#16181D` text on it.
- **Do** set lengths and clock times in Atkinson Hyperlegible Mono or tabular figures.
- **Do** route every accent use through `--accent`, so the chosen pen colour applies everywhere.
- **Do** keep header actions as plain text buttons on wide screens; icons alone below 480px.

### Don't:
- **Don't** put rows or list items in floating cards with gaps between them.
- **Don't** use yellow for anything that isn't running now.
- **Don't** show running over in red or as bold "X over"; soft amber only.
- **Don't** give highlighters solid fills or square corners.
- **Don't** hard-code an indigo or blue accent; the default pen is ink.
- **Don't** cast shadows on the main page; lift only sheets, menus and the running bar.
- **Don't** add a second margin line or decorate the margin rule.
