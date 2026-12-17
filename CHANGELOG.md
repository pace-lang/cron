# Changelog

All notable changes to `cron` will be documented in this file.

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
