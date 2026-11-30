# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Students juggling assignments, labs, essays and study sessions. They want to get through a day's work at a steady pace and still have free time. They often underestimate how long things take, forget a running timer, or take a break at the wrong moment.

The owner builds Paced and uses it every day. A small group of testers tries it and leaves notes in the Tester notes panel.

## Product Purpose

Paced is a to-do list that helps you work at a steady pace and balance work with free time. You add tasks, optionally split them into steps, put them on today's timeline, and press Start. Paced times each step, moves you through breaks and the next task, and summarises each session.

It succeeds when people follow the timer without it demanding their attention, and when their plans come to match how long things really take them.

## Positioning

Paced learns your real pace. It times your steps, then plans from how long things really take you. If your steps usually run 20% over your guesses, it plans 20% more. A task saved as a template starts from the middle of its last five real times. When you run over, Paced stays calm instead of scolding you.

## Operating Context

- Used mostly in a desktop browser (the owner uses Zen), with the page left open while working in other apps. Sound, notifications, the tab title and the pop-out timer reach people when they're not looking at Paced. Desktop notifications need the page open; on most phones Paced can only use sound and vibration.
- The Today timeline holds tasks, breaks and Google Calendar events. Google Tasks import brings in assignments from elsewhere.
- Sessions end with a summary, and History plus Your performance show focus time, pace and the times of day someone works best.

## Capabilities and Constraints

- The whole app is one file, `paced.html`, with no framework or build step. `sh build-pages.sh` copies it to `index.html` for the GitHub Pages site. It also runs opened as a local file, or as a Claude artifact.
- Tasks are saved in the browser, in the person's Claude account when it runs as an artifact, or in Firebase when they sign in on the website. `firestore.rules` means each person can only read and change their own data.
- Google Tasks and Google Calendar are read-only, website-only, and still in Google's Testing mode. Publishing the app has a lifetime cap of 100 users, so it stays in Testing until the feature set settles.
- Terms used in the app: Next up, Today timeline, Work hours, Quick tasks, checklist, steps, templates, Repeat, Schedules, Notes, Pop out timer, Your performance, History.
- Minutes are always optional. A task with no minutes counts up, and starting never begins with a question.

## Brand Commitments

- Name: Paced.
- Voice: plain, calm and kind. Talk about what was done, not how far off it was. Say a thing once.
- Layout: one centered column, with the Today timeline above the task list. The owner rejected a side-by-side wide-screen layout. On big screens, widen the column a little rather than adding columns.

## Evidence on Hand

- `README.md` lists every feature as it works today.
- There are no testimonials, user numbers, study results or press. Future work must not make any up.

## Product Principles

1. Interrupt only at natural boundaries, and only once.
2. Scale reminders, limits and suggestions to the size of the work.
3. Correct things afterwards instead of interrupting during work.
4. Starting must cost almost nothing: no required estimates, no setup before Start.
5. Don't add features that need more clicks.

## Accessibility & Inclusion

- Low distraction: few interruptions, calm wording and colour, and easy to pick up again after time away. This matters for students with attention difficulties.
- Everything must work by keyboard and read well with a screen reader, including the timeline, the charts and the timer.
