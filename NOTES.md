# Notes

## Calendar scope

The calendar uses the **proleptic Gregorian calendar** — the same leap-year rules are extended backward before 1582. This is consistent with JavaScript's `Date` object for comparison purposes.

## Year range

There is no explicit clamping on year input. The math works for any positive year (and even negative/BC years, though the month-day lookup for BC years uses the same Gregorian rules which historically did not apply). Very large years (> 275,000) may cause integer precision issues in JavaScript's 64-bit double (days since epoch exceeds `Number.MAX_SAFE_INTEGER`).

## Set behaviour

When you click **Set**, the clock stores the difference between your entered time and the current real time. The clock then ticks forward by adding real elapsed time to that offset. This means:

- The set clock drifts with the system clock (e.g. if your system clock is fast/slow, the set clock mirrors it)
- Pausing or sleeping the computer pauses the set clock too (it resumes when the system clock advances)
- Daylight saving time changes do not affect the set time — everything is linear UTC internally

## Now button

**Now** resets the clock to system time and clears the offset. All internal state returns to real time.

## Navigation

The month/year navigation buttons (`« ‹ › »`) change only the **view** — the clock underneath keeps ticking. The view auto-follows the clock unless you click a nav button.

## Known limitations

- Single HTML file, all in one
- No persistence — refresh loses any custom set time
- No timezone selector; uses the system local time for display
