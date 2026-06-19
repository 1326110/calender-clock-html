# Architecture

## Overview

Single-file application (`clock.html`) with three layers co-located:

```
┌─────────────────────────────────┐
│           HTML (layout)         │
│  ┌───────────────────────────┐  │
│  │     CSS (presentation)    │  │
│  └───────────────────────────┘  │
│  ┌───────────────────────────┐  │
│  │   JS (logic + state)      │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

No frameworks, no build tools, no dependencies.

## State

```
Global variables:
  viewY, viewM      — calendar month being displayed
  curY..curS        — current computed time values
  usingCustom       — boolean, true if user set a custom time
  offsetMs          — ms delta between custom time and real time
  realBase          — Date.now() at the moment Set was pressed
```

## Execution flow

```
Page load
  │
  ├─► Pre-fill input fields with current real time
  │
  ├─► advance()
  │     │
  │     ├─► getCurMs()
  │     │     │
  │     │     ├─► if custom: realBase + elapsed + offsetMs
  │     │     └─► if not:    Date.now()
  │     │
  │     ├─► decompose ms → h/m/s via integer division
  │     ├─► decompose days → year/month/day by subtraction
  │     ├─► update DOM (time + date-line)
  │     └─► renderCal()
  │
  └─► setInterval(advance, 1000)
        │
        └─► repeats advance() every second
```

## Set flow

```
User clicks Set
  │
  ├─► Read Y/M/D/H/m/s from inputs
  ├─► daysFromEpoch(y, m, d) → days since 1970-01-01
  ├─► targetMs = days × 86400000 + h×3600000 + m×60000 + s×1000
  ├─► realBase = Date.now()
  ├─► offsetMs = targetMs - realBase
  ├─► usingCustom = true
  └─► advance()
```

## Calendar render flow

```
renderCal()
  │
  ├─► monthDow(m, y) via Zeller's congruence → first day's weekday
  ├─► dim(m, y) → days in month (accounts for Feb leap)
  ├─► Build table cells:
  │     ├─► trailing days from previous month (class="other")
  │     ├─► current month days
  │     │     └─► today gets class="today"
  │     └─► leading days of next month (class="other")
  └─► Inject into #calBody innerHTML
```

## Key functions

| Function | Purpose |
|---|---|
| `isLeap(y)` | Leap year test: `y%400==0 || (y%4==0 && y%100!=0)` |
| `dim(m, y)` | Days in month (0-indexed month) |
| `daysFromEpoch(y,m,d)` | Days elapsed from 1970-01-01 to given date |
| `monthDow(m,y)` | Weekday of 1st of month via Zeller |
| `getCurMs()` | Returns the current logical epoch-ms (real or custom) |
| `advance()` | Main tick — recompute time + re-render |
| `renderCal()` | Rebuild calendar grid for `viewY/viewM` |
