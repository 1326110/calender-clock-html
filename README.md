# Clock + Calendar

A live clock and calendar built entirely from **pure math** — no JavaScript `Date` API methods (`getHours`, `getDay`, `getMonth`, `getFullYear`) are used. Everything derives from a single integer: `Date.now()` (milliseconds since Unix epoch, 1970-01-01 UTC).

> [!NOTE]
> This is a single HTML file — no frameworks, no build tools, no dependencies. Open it and it works.

## Features

- Real-time clock (HH:mm:ss) updating every second
- Calendar grid with today highlighted
- Navigate months/years with arrow buttons
- **Set any custom date/time** — the clock runs forward from that moment
- **Now** button to snap back to real time

> [!CALLOUT]
>
> **Pure math approach**
>
> Every value you see — hours, minutes, seconds, day-of-week, month, year — is computed from scratch using integer arithmetic and the leap-year rule, not from `Date` object getters. See `LOGIC.md` for all formulas.

## Usage

Open `clock.html` in any browser. Use the inputs at the bottom to change the clock:

```
Y [year]  M [month]  D [day]  H [hour]  m [minute]  s [second]
```

Click **Set** to start the clock at those values. Click **Now** to return to real time.

> [!WARNING]
> The set time is not persisted. Refreshing the page resets to real time.

## File Structure

```
clock.html       — single-file application (HTML + CSS + JS)
README.md        — this file
NOTES.md         — usage notes and quirks
ARCHITECTURE.md  — internal design
LOGIC.md         — math formulas explained
```

> [!NOTE]
> All documentation files use Markdown with GitHub-flavoured admonitions. `NOTES.md` covers edge cases and limitations; `ARCHITECTURE.md` describes the code structure; `LOGIC.md` contains the full set of formulas.
