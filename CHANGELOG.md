# Changelog

All notable changes to `cron` will be documented in this file.

## [0.3.0] - 2026-12-19

### Added
- `Cron.pruneStopped()` to remove stopped tasks from the scheduler's internal task list and prevent unbounded retention in dynamic workloads.
- Regression tests for `MON-SUN` day-of-week ranges and `Cron.pruneStopped()`.

### Fixed
- Support trailing `SUN` in day-of-week ranges (e.g. `0 9 * * MON-SUN`) by mapping `SUN` to `7` when at the end of a range with `start > 0`.
- Re-read `time.now()` after a task handler finishes in `_runTaskLoop()` before scheduling the next run, avoiding immediate back-to-back catch-up bursts after slow handlers.

### Changed
- **Performance:**
  - Replaced `List<bool>` in `_CronField` with a single 64-bit `int` bitmask, eliminating all 6 heap list allocations per `Schedule.parse()`.
  - Constructed second-`0` `_CronField(1, 0, 59, false)` directly for 5-field expressions instead of calling `_parseField("0", ...)`.
  - Added `_CronField.nextFrom(v)` and used it in `Schedule.nextAfter()` to jump straight to the next allowed month, hour, minute, or second.
- Updated `[environment].sdk` to `>=0.3.0` (and `example/pace.toml`), and updated `repository` to `https://github.com/pace-lang/cron`.

## [0.2.0] - 2026-12-17

### Added
- **Dart-Style Extensions (`src/extensions.pace`):**
  - `CronStringExt` on `string`: `toCronSchedule()`, `isValidCron()`.
  - `CronDateTimeExt` on `DateTime`: `matchesSchedule(sched)`, `matchesCron(pattern)`, `nextCronRun(pattern)`.
- `Cron.task(name)` and `Cron.stopTask(name)` for looking up and stopping scheduled tasks by name.

### Changed
- **Pace 0.2.0 Compatibility:** Added explicit `export` on public declarations (`Schedule`, `Cron`, `ScheduledTask`, `EVERY_*` presets, top-level helpers, and internal parser symbols imported by `schedule.pace`) and migrated `example/` and `README.md` to `{ ... }` brace imports.

## [0.1.0] - 2026-12-15

### Added
- Initial release of `cron` (pure Pace, zero native dependencies).
- `Schedule.parse(pattern)` supporting both 5-field (`min hour dom month dow`) and 6-field (`sec min hour dom month dow`) cron expressions, `@yearly`/`@annually`, `@monthly`, `@weekly`, `@daily`/`@midnight`, `@hourly` macros, `*`, `*/step`, `a-b`, `a-b/step`, comma lists, named months (`JAN`–`DEC`), and named weekdays (`SUN`–`SAT`, `0`/`7` for Sunday).
- Preset constants including second-level (`EVERY_SECOND`, `EVERY_5_SECONDS`, `EVERY_10_SECONDS`, `EVERY_15_SECONDS`, `EVERY_30_SECONDS`), minute/hour (`EVERY_MINUTE`, `EVERY_5_MINUTES`, ..., `EVERY_HOUR`, `EVERY_2_HOURS`, `EVERY_6_HOURS`, `EVERY_12_HOURS`), and calendar presets (`EVERY_DAY_AT_MIDNIGHT`, `EVERY_DAY_AT_1AM`, `EVERY_DAY_AT_NOON`, `EVERY_WEEK`, `EVERY_WEEKDAY`, `EVERY_WEEKEND`, `EVERY_MONTH`, `EVERY_YEAR`).
- `Cron` scheduler (`schedule`, `scheduleWith`, `tasks`, `stopAll`, `close`) and `ScheduledTask` (`isRunning`, `pause`, `resume`, `stop`, `nextRun`, `nextRuns`).
- Top-level helpers `parse(pattern)`, `isValid(pattern)`, `matches(pattern, dt)`, and `nextAfter(pattern, dt)`.
