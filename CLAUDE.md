# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A month calendar for a 2-2-3 shift rotation (Day, Night, Off, repeating every 28 days) in one file, `index.html`, with its CSS and JavaScript inline. The single file is a requirement: don't split it up.

Keep the plain-language comments that explain why, prefer simple constructs over clever ones, and explain how changes to the JavaScript work.

## Commands

There is no build step, linter, test suite or dependency to install. To run the app:

```
open index.html
```

To check the starting page without a visible browser, print its DOM after the JavaScript has run:

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --user-data-dir="$(mktemp -d)" --dump-dom "file://$PWD/index.html"
```

This uses an empty profile, so it only shows the current month with the original settings. Checking clicks, settings or persistence needs a browser that can be clicked and reloaded.

To check the date logic, run STEP 1 and STEP 4 in Node (they don't touch the page). Change `TZ` to try other time zones:

```
TZ=America/New_York node -e '
const js = require("fs").readFileSync("index.html", "utf8");
const step = (n) => js.split("// ---------- STEP ")[n];
const code = [1, 4].map((n) => "// " + step(n)).join("\n");
const getShift = new Function(code + "\nreturn getShift;")();
console.log(getShift(new Date(2027, 0, 22))); // Night, cycle day 19
'
```

## Architecture

The script is organized as numbered `STEP 1` to `STEP 8` comment sections. Keep the numbering consistent.

- **`settings` is the source of truth; no shift is ever stored per date.** It is `{ startDate: "2026-12-07", pattern: ["D", "D", "O", ...], times: { D: { start, end }, N: { start, end } } }`. `getShift(date)` works out the shift for any date from it, and `render()` redraws the calendar, legend and details panel.
- **The letters `D`, `N` and `O` link everything:** the pattern, `shiftNames`, the keys of `times` and the CSS classes `shift-D`, `shift-N` and `shift-O`. A new shift type also needs changes to `isValidPattern()`, `isValidTimes()`, `nextLetter` in `renderPattern()`, the legend and the time boxes.
- **Settings are edited as a draft.** Pattern clicks change `draftPattern` and the other values stay in their inputs until `handleSave()` validates them all and replaces `settings`. Opening Settings refills the form from `settings`, which discards unsaved changes. Reset only fills in the original values; it doesn't save.
- **Storage** is one `localStorage` entry, `shift-calendar-settings`, holding `settings` as JSON. When adding a setting, fall back to its default if it is missing, as `loadSettings()` does for `times`, so the user's saved start date and pattern survive.

## Behavior to preserve

- Never use `new Date("2026-12-07")`: JavaScript reads it as UTC midnight, a day early in the Americas. Use `textToDate()`.
- Count days with `getDayNumber()`, which uses `Date.UTC`. Subtracting local dates breaks when the clocks change.
- The double `%` in `getShift()` keeps dates before the start date working. They show the rotation counted backwards, with a note in the details panel.
- The pattern is always 28 days. `isValidPattern()` rejects any other length.
- Weeks start on Monday, to match the rotation.
- Times are stored as 24-hour `HH:MM` text, which is what time inputs use and what makes comparing them as text work. An end earlier than the start means the next day; equal times are rejected.
- A night shift belongs to the date it starts on, so the next morning's date can still show Off.
- Missing or damaged saved data gives the original rotation instead of an error.
- Every date shows its shift as text as well as color. On small phones, CSS hides all but the first letter.
- Redrawing replaces the buttons, so click handlers put keyboard focus back on the new one.
