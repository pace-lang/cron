# cron

Pure-Pace **5-field & 6-field (seconds) cron** scheduler and parser built on `std.datetime` — inspired by Dart `cron`, ElysiaJS `cron`, and Bun `cron`.

## Installation

```bash
pace add cron
```

## Quickstart

### 1. Background `Cron` Scheduler (Dart & Elysia style)
```pace
import cron { Cron, Schedule, EVERY_5_SECONDS }

fn main() {
    let c = Cron()

    let job = c.schedule(EVERY_5_SECONDS, () => {
        println("tick!")
    }, name: "heartbeat")!

    let custom = c.scheduleWith(Schedule.parse("*/3 * * * *")!, () => {
        println("every 3 minutes")
    }, name: "cleanup")

    println("next run: ${job.nextRun()!.toIsoString()}")
    job.pause()
    job.resume()
    c.close()
}
```

### 2. Schedule Matching & Next-Run Calculation
```pace
import cron { Schedule, EVERY_15_MINUTES }
import std.datetime { DateTime }

fn main() {
    let s = Schedule.parse(EVERY_15_MINUTES)!
    let start = DateTime.parseIso("2026-12-15T10:05:00Z")!

    println("matches: ${s.matches(start)}")
    println("next: ${s.nextAfter(start)!.toIsoString()}")
}
```

## Supported Syntax

- **5-field:** `minute hour day-of-month month day-of-week`
- **6-field (with seconds):** `second minute hour day-of-month month day-of-week`
- **Operators:** `*`, `*/step`, `a-b`, `a-b/step`, `a,b,c`
- **Macros:** `@yearly`, `@annually`, `@monthly`, `@weekly`, `@daily`, `@midnight`, `@hourly`
- **Preset Constants (`cron.*`):**
  - Seconds: `EVERY_SECOND`, `EVERY_5_SECONDS`, `EVERY_10_SECONDS`, `EVERY_15_SECONDS`, `EVERY_30_SECONDS`
  - Minutes & Hours: `EVERY_MINUTE`, `EVERY_5_MINUTES`, `EVERY_10_MINUTES`, `EVERY_15_MINUTES`, `EVERY_30_MINUTES`, `EVERY_HOUR`, `EVERY_2_HOURS`, `EVERY_6_HOURS`, `EVERY_12_HOURS`
  - Days / Weeks / Months / Years: `EVERY_DAY_AT_MIDNIGHT`, `EVERY_DAY_AT_1AM`, `EVERY_DAY_AT_NOON`, `EVERY_WEEK`, `EVERY_WEEKDAY`, `EVERY_WEEKEND`, `EVERY_MONTH`, `EVERY_YEAR`

## API Overview

- `Cron(utc = true)` — `.schedule(pattern, handler, name = "job")`, `.scheduleWith(schedule, handler, name = "job")`, `.tasks()`, `.task(name)`, `.stopTask(name)`, `.stopAll()`, `.close()`
- `ScheduledTask` — `.isRunning()`, `.pause()`, `.resume()`, `.stop()`, `.nextRun()`, `.nextRuns(count = 5)`, `.runCount`, `.paused`, `.stopped`
- `Schedule.parse(pattern)` — `.matches(dt)`, `.nextAfter(dt)`, `.nextN(dt, count)`, `.hasSeconds`, `.toString()`
- Top-level helpers: `cron.parse(pattern)`, `cron.isValid(pattern)`, `cron.matches(pattern, dt)`, `cron.nextAfter(pattern, dt)`
- Extensions (`import cron { CronStringExt, CronDateTimeExt }`):
  - `CronStringExt` on `string`: `.toCronSchedule()`, `.isValidCron()`
  - `CronDateTimeExt` on `DateTime`: `.matchesSchedule(sched)`, `.matchesCron(pattern)`, `.nextCronRun(pattern)`

## Local Development

```bash
pace check
pace test
cd example && pace run
```
