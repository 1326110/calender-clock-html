# Logic & Formulas

All time values are computed from a single source: **milliseconds since Unix epoch** (1970-01-01 00:00:00 UTC).

## 1. Core decomposition

Given `ms` (milliseconds since epoch):

```
totalSeconds = floor(ms / 1000)
totalMinutes = floor(totalSeconds / 60)
totalHours   = floor(totalMinutes / 60)
totalDays    = floor(totalHours / 24)

hours   = totalHours   % 24
minutes = totalMinutes % 60
seconds = totalSeconds % 60
```

## 2. Day of week

Jan 1, 1970 was a Thursday. The weekday cycles every 7 days.

```
dayOfWeek = (totalDays + 4) mod 7
```

Where 0 = Sunday, 1 = Monday, ..., 6 = Saturday.

## 3. Leap year

```text
isLeap(y) = (y mod 400 = 0)  or  (y mod 4 = 0 and y mod 100 ≠ 0)
```

| Year | Leap? |
|------|-------|
| 2000 | Yes (divisible by 400) |
| 2024 | Yes (divisible by 4, not by 100) |
| 2100 | No (divisible by 100, not by 400) |

## 4. Days per month

```
Jan  31      Jul  31
Feb  28/29   Aug  31
Mar  31      Sep  30
Apr  30      Oct  31
May  31      Nov  30
Jun  30      Dec  31
```

February has 29 days if `isLeap(year)`.

```
dim(m, y) = MD[m] + (m = February AND isLeap(y) ? 1 : 0)
```

## 5. Total days from epoch

```text
daysFromEpoch(y, m, d) = Σ (days in each year 1970..y-1)
                       + Σ (days in each month 0..m-1 of year y)
                       + (d - 1)
```

## 6. Days → year/month/day

Walk backwards:

```
rem = totalDays
year = 1970

while rem >= daysInYear(year):
    rem -= daysInYear(year)
    year++

month = 0
while rem >= dim(month, year):
    rem -= dim(month, year)
    month++

day = rem + 1
```

## 7. Zeller's congruence

Used to find the weekday of the **1st of any month** (for calendar layout).

Zeller's formula (adapted for proleptic Gregorian, where months are numbered March=3 .. February=14, and year is shifted when month is Jan/Feb):

```
Given month M (1-12), year Y:

if M < 3:
    M += 12
    Y -= 1

q = 1                       # day of month (1st)
m = M                       # adjusted month (3..14)
K = Y mod 100               # year within century
J = floor(Y / 100)          # zero-based century

h = (q + floor(13(m+1)/5) + K + floor(K/4) + floor(J/4) - 2J) mod 7
```

Where h = 0 → Saturday, 1 → Sunday, ..., 6 → Friday.

We normalise to 0 = Sunday by adding 7 and modding.

## 8. Custom time offset

When the user clicks **Set**:

```
targetMs = daysFromEpoch(y, m, d) × 86400000
         + h × 3600000
         + m × 60000
         + s × 1000

realBase  = Date.now()      (real time at Set moment)
offsetMs  = targetMs - realBase

logicalMs = realBase + elapsed + offsetMs
```

Where `elapsed = Date.now() - realBase` (time since Set was pressed).

This makes the logical clock tick forward at real speed, anchored at the user's chosen moment.
