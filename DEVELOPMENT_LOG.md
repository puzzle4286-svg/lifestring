# Development Log

## 2026-11-11 – Phase 0: inspection and planning

**Environment found**
- Empty Git repo on `main`, remote `origin` → GitHub `puzzle4286-svg/Time-Tracking-App` (empty).
- Flutter 3.44.2 stable, Dart 3.12.2. Android SDK 36.1, build-tools 36.1,
  Android Studio JBR 21, AVD `Pixel_10_Pro`. Android licenses accepted by the developer.

**Work completed**
- `flutter create` (org `io.github.puzzle4286svg`, Android + Linux).
- Removed `cupertino_icons` (unused); strict analyzer settings and extra lints.
- `.gitignore` extended for secrets and local exports.
- Minimal app shell (`lib/main.dart`, `lib/app/app.dart`) with a smoke test.
- All documentation files; schema and tracking design in ARCHITECTURE.md;
  decisions D1–D11 including confirmed product defaults.

**Decisions of note**
- No `tracking_state` table: the single open entry is the active state (D7).
- No historical name snapshot column: soft-deleted activity rows keep history
  readable (D8).

**Testing performed**
- `dart format`, `flutter analyze`, `flutter test` (smoke test).

**Next steps**
- Phase 1: clock, database + migrations, models, repositories, seeding, themes.

## 2026-11-11 – Phase 1: foundation

**Work completed**
- Dependencies: `sqflite`, `path`; dev `sqflite_common_ffi`.
- Schema v1 via an ordered migration map; `PRAGMA foreign_keys = ON`;
  downgrades refused with a clear error rather than resetting data.
- Models, repositories, idempotent transactional seeding, `Clock`.
- Theme builder (light/dark/black) and five accent palettes; persisted settings
  via `SettingsController`.
- Temporary home showing the active activity.

**Problems and solutions**
- Seed tests failed comparing a UTC `DateTime` with the local one read back:
  same instant, different representation. Tests now use local times; recorded as D12.

**Testing performed**
- 22 tests (schema constraints incl. single-open-entry index, FK restrict,
  CHECKs; seeding; reopen persistence; settings; themes) pass under the
  system timezone and `TZ=America/New_York`. `flutter analyze` clean.
- Android emulator (Pixel_10_Pro): installed debug APK, launched, force-stopped,
  relaunched; pulled DB shows schema v1, Free Time + Unavailable, one open
  entry with the original start time.

**Next steps**
- Phase 2: `TrackingService` (switching, reconciliation, midnight splitting,
  durations) with DST tests.

## 2026-11-11 – Phase 2: core tracking

**Work completed**
- `TimeRange` and local-day helpers; `trackedInRange` duration calculation.
- `TrackingService` with transactional `reconcile()` / `switchTo()`, midnight
  splitting for any number of missed days, and defensive recovery.
- `main.dart` reconciles at startup instead of reading entries directly.
- `tool/test_timezones.sh` timezone matrix.

**Problems and solutions**
- Fixture-created in-memory databases were silently shared (sqflite reuses
  single-instance `:memory:` handles), so a second fixture saw the first's
  activities. `openAppDatabase` now accepts `singleInstance`; tests pass false
  for in-memory databases.
- Checked how Dart resolves non-existent / repeated midnights (Havana) and
  recorded it (D18).

**Testing performed**
- 57 tests pass. DST tests ran in Europe/Berlin, America/Havana,
  Australia/Lord_Howe, Europe/London, America/New_York and were correctly
  skipped in UTC, Asia/Kolkata, Pacific/Kiritimati, Pacific/Pago_Pago.
- Not re-verified on the emulator (it was closed); scheduled for Phase 3.

**Next steps**
- Phase 3: main screen, grid, lifecycle-driven reconcile, display ticker,
  theme/accent settings UI.

## 2026-11-11 – Phase 3: main interface

**Work completed**
- Home screen with header (name, session, today) and a 2×4 grid filling the
  space above the navigation bar; tap switches, long-press edits.
- Activity setup/edit bottom sheet; `ActivityService` for create/update.
- App shell with bottom navigation, lifecycle-driven reconcile.
- Settings: Light/Dark/Black segmented control, five accent swatches, about.

**Problems and solutions**
- On the emulator, the active tile shrank to its text height while empty slots
  filled their cells. Tiles now use `SizedBox.expand`; a widget test asserts
  all eight tiles have equal size.
- Accent swatches were announced twice by TalkBack ("Rose Rose");
  `excludeSemantics` on the labelled wrapper fixes it.
- Theme changes animate (~200 ms); the settings widget test now settles.
- Launcher label was the package name; set to "Time Tracker".

**Testing performed**
- 77 tests pass in all seven timezones of `tool/test_timezones.sh`.
- Emulator (Pixel_10_Pro, debug): first-run grid, setting up slot 2, switching,
  force-stop + relaunch (entries 22:54:59–22:56:14 Free Time, then Gaming open),
  home + return (timer continued from stored start), Black + Rose, Light.

**Next steps**
- Phase 4: activity deletion with history options, history list, entry
  editing/splitting/deleting with overlap resolution.

## 2026-11-11 – Phase 3 revisions from developer feedback

**Requested**
- Grid as 2 rows × 4 columns.
- A dedicated History page: a vertical timeline to scroll back indefinitely,
  activities beside the line, block length proportional to duration.
- Today's total must not lose seconds across switches.
- Timestamp storage spec: UTC epoch microseconds, UTC on read.

**Work completed**
- `lib/util/timestamps.dart` as the single conversion point; schema v2
  migration; `SystemClock` returns UTC; models return UTC.
- Grid constants (`gridRows`, `gridColumns`) and vertical tile layout.
- `HistoryService`, `DayTimeline`, `HistoryScreen`; new History tab.

**Problems and solutions**
- 23 test assertions compared UTC values with local `DateTime`s via `==`;
  added an `isMoment` matcher that compares instants.
- A first list-style day page was replaced mid-way by the timeline design
  after clarification.

**Testing performed**
- 92 tests pass in all seven timezones (new: migration v1→v2, raw storage
  format incl. microsecond precision, seconds accumulation, timeline
  proportions / labels / 24:00 / running entry, history service clipping and
  deleted activities, grid geometry, history scrolling to past days).
- Emulator: existing v1 database migrated to v2 on launch (values ×1000,
  same wall-clock times); 2×4 grid; History timeline shows the 1-minute
  Free Time sliver and the running Gaming block.

**Next steps**
- Developer review, push, then Phase 4.

## 2026-11-11 – Review round 2

**Requested**
- Grid at ~25% of its height; icon-only tiles (pause/play) in activity colour.
- No UI stretching when scrolling past the ends of History.
- Every entry visible on the timeline regardless of length; more zoom.

**Work completed**
- `ActivityTile` rewritten; grid rows fixed at 64 dp, placed at the bottom.
- `scrollBehavior.copyWith(overscroll: false)` on `MaterialApp`.
- `TimelineLayout` (pure, tested) with minimum block height; 4 px/min.
- History day loads share futures and are guarded by a generation counter so
  a load finishing after a tracking change cannot re-insert stale entries
  (found while fixing a lint).
- History toolbar moved out of the overlay (it covered the day header).

**Testing performed**
- 98 tests pass in all seven timezones.
- Emulator: compact grid; six 3–4 s entries all labelled on the timeline;
  mid-drag screenshots at both ends show no stretch.

## 2026-11-11 – Review round 3

**Requested**
- More accents; horizontally scrollable selector with remembered position.
- Remember History's scroll position; update History live, including moving
  the view along with now.

**Work completed**
- `UiStateStore`; 14 accent palettes; scrollable accent row.
- History rewritten around time anchors: `TimelineLayout.timeOf`,
  1-second refresh, follow-now, position keeping, saved/restored anchor,
  in-place refresh on tracking changes.

**Problems and solutions**
- The first position-keeping test passed even with the feature disabled
  (Flutter already keeps position when an off-screen, unlaid-out item
  grows). Added a test where today is partly visible; it exposed two bugs:
  anchors computed with the live clock instead of the built `now`, and
  double correction when the list compensates by itself. Replaced the
  prediction with before/after measurement (D28). Verified the test fails
  with the feature disabled.

**Testing performed**
- 107 tests pass in all seven timezones.
- Emulator: accent row position identical after tab switch and app restart;
  History running entry 9m → 10m and day total 47m → 48m without leaving
  the tab; History position identical after tab switch and restart (stored
  anchor 23:28:25).

## 2026-11-11 – History grid lines

- Added solid hour / dashed half-hour lines (`_GridPainter`) behind the
  timeline entries, using the shared time → y mapping.
- Tests: 48 marks per day alternating, marks only before now for today,
  strictly increasing and in-range on DST days, line positions match layout.
  111 tests pass in all seven timezones.
- Emulator (dark mode): dashed 22:30, solid 23:00, dashed 23:30 exactly at
  the 23:30 entry boundary.

## 2026-11-12 – Phase 4: activity and history management

**Developer rules** for entry editing: change activity; change start/end
with confirmation of overridden entries; delete with fill previous /
following / split evenly. Split-into-two kept from the original spec.

**Work completed**
- Repository helpers (by id, adjacency queries, bounds, reassignment,
  soft delete); `splitAtLocalMidnights` shared with `TrackingService`.
- `ActivityService.delete` with `HistoryChoice`; delete dialog.
- `EntryEditService` with dry-run planning for retime; entry editor sheet and
  dialogs; tap-to-edit on timeline blocks; History refreshes on any edit,
  rename or deletion.

**Problems and solutions**
- Neighbour fill on shrink initially extended into time another entry got
  when an entry was moved elsewhere entirely; now limited to old-minus-new.
- Widget tests found the entry sheet overflowing on short screens; the sheet
  is now scroll-controlled.

**Testing performed**
- 147 tests pass in all seven timezones.
- Emulator: entry sheet, delete options (both neighbours) and start/end
  dialog render correctly in dark mode; live midnight split observed
  (Developing 23:56–24:00 and 00:00–now).

**Next steps**
- Developer review, then Phase 5 (goals).

## 2026-11-12 – Phase 4 review

**Requested**: remove split; an activity may only follow itself at midnight;
replace the day total with an "Info" placeholder; real edits on the emulator
allowed.

**Work completed**: split removed from service, UI and tests;
`mergeSameActivityNeighbours` applied after every edit and after moving a
deleted activity's history; delete offers a single option when both
neighbours match; History day header shows "Info ›".

**Testing performed**
- 151 tests pass in all seven timezones (new: merge after change / delete /
  retime / move-to, no merge across midnight, single delete option, header).
- Emulator, real edits: deleted a 3 s Gaming between two Free Time entries →
  one Free Time 23:26:45–23:26:56; moved a Gaming end to 23:32 → confirmation
  listed "Free Time … removed" and "Gaming … shortened", result one Gaming
  entry 23:27:03–23:32:57.

## 2026-11-12 – Edit confirmation redesign, freed-time choices, midnight fix

**Requested**: fix the "23:32 – 23:32" display; cleaner, grouped
confirmation in History style; make entries around midnight editable with
fill options.

**Findings**
- Two separate midnight problems: (1) freed time went to the same-activity
  entry on the other side of midnight and was merged straight back, undoing
  the edit; (2) the date picker received a UTC `now` whose date was still
  yesterday after local midnight, asserted, and the tap did nothing (found
  in the emulator log while testing).

**Work completed**
- `freedRanges` + `fills` in `retime`; fill dialog (neighbour / another
  activity / leave empty); `EntryStrip` shared with the timeline;
  grouped `_EffectsDialog`; `formatDurationPrecise` for dialogs; local
  picker bounds.

**Testing performed**
- 162 tests pass in all seven timezones (new: freed ranges, fills incl.
  invalid, midnight shrink/start-later, full picker-driven confirmation
  flow, picker with UTC bounds — fails without the fix).
- Emulator, real edits: yesterday's Developing 23:56–24:00 ended at 23:58
  and the freed 2 min filled with Free Time (today's Developing untouched);
  Gaming end moved to 23:57 → grouped confirmation (removed Free Time 3s,
  shortened Developing), applied correctly.

## 2026-11-12 – Default activity, no empty time

**Requested**: never allow empty time; add a built-in "Default" activity
that starts on first launch (empty grid), cannot be deleted or used from the
grid, and is offered last in fill choices; fill dialog shows the activities
directly with "(previous)/(following)".

**Work completed**: `SystemRole` + schema v3; seeding on Default; Default
allowed as successor / history target / fill / activity change; "leave
empty" replaced by an activity choice; fill dialog is an activity list.

**Testing performed**
- 168 tests pass in all seven timezones (new: first launch with empty grid,
  deleting the only grid activity while running hands over to Default,
  switch to Default, fill list order, Default fill, no-gap defaults,
  migration adds Default).
- Emulator: upgrade migrated the existing database to v3 (Default added,
  user activities untouched); real edit: Gaming end 23:32:57 → 23:30, fill
  list "Free Time / Developing (following) / Default", chose Default →
  Default 23:30:00–23:32:57, no gap. Fresh-install behaviour verified by
  widget test only (not wiping the emulator's data).

## 2026-11-12 – Phase 5: goals

**Work completed**
- `Goal` model with a calendar-field anchor; schema v4; repository.
- `goalPeriodAt` (hour/day/week/month, any length, DST-aware, month-end
  clamping, works before the anchor) and `goalProgress` (min/max/both).
- `GoalService` with validation (also enforced by table CHECKs).
- Goals page with live progress cards and a full-screen editor, reached via
  long-press → Goals.

**Problems and solutions**
- The editor's validation message sat at the bottom of the form, out of view
  on short screens (found by a widget test); moved to the top.

**Testing performed**
- 204 tests pass in all seven timezones (36 new goal tests incl. a year-long
  sweep over six rules, the three spec examples, DST in the local zone, and
  four UI flows).
- Emulator: migration to v4; created "every day from 00:00, min 1 h, max
  2 h" for Developing; card showed 1h 2m of 1h 0m · 103% and 57m left,
  matching the entries (Developing 00:05:00–01:07:18).

## 2026-11-12 – Phase 6: insights

**Requested addition**: a global period selector that steps back/forward and
drives all charts.

**Work completed**
- `InsightPeriod` (ranges, shift, labels, relative names), pure
  `activityDistribution` and `comparePeriods`, `InsightsService`.
- `DonutChart` (CustomPainter) and `ComparisonBars`; Insights screen;
  History "Info" → Insights day.

**Decisions**: no chart dependency (D37); comparison of in-progress periods
cut at the same elapsed point (D38).

**Problems and solutions**
- Widget tests could not find off-screen sections of the lazily built list;
  tests now scroll to them. The Info-link test tapped a barely visible
  button; it now ensures visibility first.
- "73h 34m into the period" was hard to read on the emulator; the note now
  names the cut-off moment of the previous period.

**Testing performed**
- 223 tests pass in all seven timezones.
- Emulator: Today (66% / 34%, "Today vs Yesterday" with note) and This week
  (Gaming / Free Time / Developing / Default) with real data.

## 2026-11-12 – Insights review

**Requested**: list unused activities; full periods instead of truncating;
rest of today as Default (Insights only); no donut total; Default always
last; previous periods without data count zero.

**Work completed**: `activityDistribution` gained `shown` and
`fillActivityId`; `comparePeriods` compares full periods; shared
`sortDefaultLast`; donut centre removed; truncation note replaced by a
one-line "Time after … counts as Default", which was then removed at the
developer's request.

**Testing performed**
- 222 tests pass in all seven timezones.
- Emulator: Today = Free Time 4%, Gaming 3%, Developing 0%, Default 92%
  (rest of the day); "Today vs Yesterday" over full days, Default last.

## 2026-11-12 – Linux desktop for development

**Requested**: develop on the Linux app instead of the emulator if feasible.

**Work completed**: `sqflite_common_ffi` is now a runtime dependency; on
Linux `main.dart` opens the database through FFI in
`~/.local/share/time_tracker` (D39).

**Testing performed**
- `flutter analyze` clean; 222 tests pass.
- `flutter run -d linux`: app launched, fresh database created and seeded.

## 2026-11-12 – Phase 7: export and backup

**Work completed**
- `services/export/`: `csv_export.dart` (pure CSV builder, D42),
  `backup_format.dart` (file format, column list, validation, D40),
  `backup_service.dart` (read the database, restore in one transaction, D41),
  `backup_files.dart` (system dialogs behind an interface).
- `app/app_root.dart`: `AppServices.load` (moved from `main.dart`) and
  `AppRoot`, which reloads all services and rebuilds the app after a restore.
- Settings "Data" section with export, backup and restore; confirmation shows
  the backup's date and counts; errors say the current data was not changed.
- New dependency `file_picker` 13.3; dev `integration_test` (SDK).

**Problems and solutions**
- `PRAGMA table_info` reports `settings.key` (TEXT PRIMARY KEY) as nullable;
  the schema test skips primary keys.
- Native window cannot be driven on Wayland (no input tool), so the
  desktop check is an integration test on the Linux build instead.

**Testing performed**
- 245 tests pass in all seven timezones; `flutter analyze` clean.
- `flutter test integration_test -d linux`: real app with a database file:
  set up an activity, CSV export + backup written to disk, data changed,
  restore → "Backup restored", original data back.
- Not yet done: real system dialogs (XDG portal on Linux, Storage Access
  Framework on Android).

## 2026-11-12 – Phase 8: final testing and polish

**Work completed**
- Insights period selector pinned above the scrolling results.
- Dark launch splash / startup window; `libsqlite3.so` excluded from the
  APK (D43).
- ARCHITECTURE, TASKS, CHANGELOG and decisions updated.

**Problems and solutions**
- The emulator had been reset since the last session (the app's first
  install time was the install made in this phase), so it started empty;
  not caused by the app.
- The unused SQLite library could not be avoided through the `sqlite3`
  package's options without breaking Linux and tests; excluded in Gradle
  instead.

**Testing performed**
- `flutter analyze` clean; 245 tests pass in all seven timezones (run once).
- Emulator (Pixel_10_Pro, debug): dark startup screen on cold launch; set up
  and started an activity; background → resume and force-stop → relaunch
  both continued the timer from the stored start; backup saved to Downloads
  through the system save dialog (file contents checked with adb); Light
  theme; restore through the system picker (JSON filter) → confirmation
  "1 activity, 2 time entries, 0 goals" → Dark and the running activity back,
  "Backup restored"; History and Insights render.

## 2026-11-12 – History range loading and scalability check

**Requested**: fix slow "Jump to date" (expected use: a year or more); is
the app scalable to a year of entries?

**Work completed**: `HistoryService.entriesForDays`, `_ensureLoadedUpTo`
in the History screen, calendar-difference day index (D44).

**Problems and solutions**
- The first version took 951 ms for a year because of per-entry local-time
  conversions; precomputed day boundaries and integer comparison: 142 ms.
- The equivalence test compared the new code with itself once
  `entriesForDay` delegated to it; it now uses the repository's SQL overlap
  query per day as the reference.

**Testing performed**
- History service, year-of-history widget test (one range query, < 10
  single-day loads) and History screen tests: 33 tests in all seven
  timezones. Benchmarks in D44 (throwaway test, not committed).

## 2026-11-12 – Activity icons, active highlight, goals on the main screen

**Requested**: icon choice for activities shown on tiles instead of
pause/play; a different way to show the active activity; goal progress on
the main screen as one bar scaled to the period with min/max marks.

**Work completed**: schema v5 with `activities.icon` and backup row upgrade
(D45); muted / full-colour tiles with ring and glow (D46); `HomeGoals`,
`GoalPeriodBar`, `GoalService.gridProgress` (D47). Editor sheet scrolls.

**Problems and solutions**
- The editor sheet got taller, so its lower buttons are off screen in the
  800×600 widget tests; tests scroll them into view (on phones the sheet
  scrolls).
- The schema bump would have made existing v4 backups unrestorable; added
  row upgrades for older backups.

**Testing performed**
- Only the affected tests: screens (app, first launch, data section),
  database, export, goal service, activities, new bar and icon tests
  (105 + new, all pass); analyze clean.
- Emulator (existing database): v4 → v5 migration kept the data; icon picker,
  book icon on the active tile with glow, muted Gaming tile; a daily min 1 h /
  max 2 h goal shown as one bar with marks near the left edge.

## 2026-11-12 – Goal bar design chosen

**Requested**: try three bar designs; then keep A with a more vivid red,
show it under today's total, only for the running activity, with the goal
name and without the activity name.

**Work completed**: `goal_bars.dart` with designs A (zones), B (steps) and C
(ring) shown side by side; after the choice, B and C removed, vivid
`goalOverColor`, `gridProgress(activityId:)`, list aligned to the top.

**Testing performed**
- Affected tests only: bar geometry, goal service, main-screen goal widget
  test (only the running activity's goals, switching activities, position
  under the header). Analyze clean.
- Emulator: all three designs in the over-maximum state; then design A with
  the developer's own two Gaming goals under the header.

## 2026-11-12 – Device testing, Neon look, History text scale

**Requested**: test the build on the developer's phone (Fairphone 5,
Android 15) over adb; remove the tile glow, then bring it back as an
optional Neon look with a switch; glowing activity dots; fix a sub-pixel
overflow in History.

**Work completed**: Neon switch in Settings → Appearance (D48): `Neon`
theme extension, glow on the active tile, timer, goal bars, donut,
comparison bars, entry edges, selected tab and every activity dot (shared
`ActivityDot`); inactive tiles as dark outlines. History decides between
one- and two-line labels by measuring the text at the system text scale.

**Problems and solutions**
- The phone uses 1.15x system font size; the fixed 48 px two-line
  threshold overflowed by up to ~2 px. Reproduced in a widget test.
- Adding the Neon switch made Settings taller, so the data-section tests
  tapped "Restore from backup" under the navigation bar; they now scroll it
  fully into view.
- Glow on very short bars and drawing order in the donut looked wrong on
  the device; short bars no longer glow, donut glows are drawn first.

**Testing performed**
- Affected tests only: settings, theme, screens, widgets (all pass);
  analyze clean.
- Phone: setup of activities with icons, active highlight, goal bar under
  and over the maximum, background/resume and force-stop/relaunch, History,
  Insights, Light/Blue, JSON backup and restore through the system dialogs,
  CSV export (file contents checked with adb). Neon checked on Track,
  History and Insights with the developer's own data (not changed).

## 2026-11-12 – Home-screen task switcher

**Requested**: a minimal home-screen widget to switch activities with one
tap, without opening the app.

**Work completed**: `SwitcherWidget` (Dart) draws the eight tiles as PNGs
like the app's tiles and redraws on tracking, activity and settings
changes; `SwitcherWidgetProvider` (Kotlin) shows them and sends taps to a
background Dart isolate that calls `TrackingService.switchTo` (D49).
New dependency `home_widget` 0.10.

**Problems and solutions**
- sqflite shares single database instances per path across the whole
  process; the tap handler opens its own connection so closing it cannot
  close the app's.
- Size took three tries on the phone: stretched tiles were too big, fixed
  44 x 35 dp too small, 64 x 51 dp needed more than one launcher cell row
  (cells are about 75 x 91 dp), so the frame became 4 x 3. Final: flatter
  tiles that fill a 4 x 1 widget.
- The Neon glow was cut off in a square at the image edge; the widget uses
  a tighter glow that fits in the tile gap.

**Testing performed**
- New tests for tile drawing, widget state and tap links; affected app
  tests pass; analyze clean.
- Phone: tap switched to Eating and back without opening the app, the
  widget redrew, the app showed the switch on open; no errors in the log.

## 2026-11-12 – Edit sheet above the nav bar, grid rearranging

**Requested**: the phone's navigation bar hid the "Delete activity" button
in the long-press sheet; a way to rearrange the 4 x 2 grid.

**Work completed**
- The activity editor sheet pads its bottom by the larger of the keyboard
  inset and the system bar padding (the app draws edge to edge, so the
  sheet reached under the navigation bar).
- `ActivityService.move` puts an activity in another slot, swapping with
  the activity already there, in one transaction. New `ArrangeGridPage`
  (from the editor's "Rearrange grid" button): drag and drop, or tap a tile
  and then its destination.

**Problems and solutions**
- The unique live-position index rejects a direct swap, so the moved
  activity is taken off the grid (position null) inside the transaction
  first.

**Testing performed**
- New service tests (swap, move to an empty slot, invalid moves) and
  widget tests (sheet buttons above a faked 144 px navigation bar; it
  fails without the fix; rearranging by tap and drag); affected tests
  pass; analyze clean.
- Release build installed on the phone over the existing app (data kept).

## 2026-11-12 – App icon (Neon / Flat), version 0.1.1

**Requested**: a real app icon; the developer liked both grid drafts and
asked for a choice in the app, Neon by default. Version 0.1.1.

**Work completed**: `tool/generate_app_icons.py` generates both icons
(adaptive vectors, monochrome layer, PNG fallbacks, Settings previews);
two launcher activity-aliases switched by `AppIcon.kt` over the
`time_tracker/app_icon` channel; `AppIconService` and the Settings "App
icon" section (Android only) (D50).

**Testing performed**
- Widget tests with the channel mocked: default Neon, switching, stored
  choice, unknown values; screen tests pass; analyze clean.
- Phone: release build installed, the launcher lists `.IconNeon` only, no
  errors in the log.

**Problems and solutions**
- Switching closed the app: disabling the launcher alias the app was opened
  through finishes its activity (log: `wm_destroy_activity … IconNeon,
  finish`; same process before and after). The choice is now applied in
  `onStop`, after the user leaves the app.
- Phone after the fix: Flat → Neon in Settings, the app stayed open with
  "The new icon appears after you leave the app."; Home switched the
  launcher entry to `.IconNeon` with no crash; the app reopened from it.

## 2026-11-13 – Renamed to Lifestring

**Requested**: after a naming discussion the developer chose Lifestring.

**Work completed**: launcher label, app title, Settings name, Linux window
title, backup / CSV file names and the backup error message now say
Lifestring; internal identifiers kept so data and old backups keep working
(D51). README title and status updated.

**Testing performed**
- Export, screen and widget tests pass; analyze clean.
- Phone: installed over 0.1.1 (data kept); the launcher label is Lifestring.

## 2026-11-13 – Insights swipe, scroll position kept

**Requested**: change the Insights period by swiping left or right; changing
it should not reset the scroll position. Phone disconnected, so checked on
the Linux build.

**Work completed**: horizontal swipe on Insights (same rules as ‹ ›); the
previous results stay, dimmed, while a new period loads (D38).

**Problems and solutions**
- The scroll reset came from the loading spinner replacing the charts: the
  list became one spinner tall, so its offset was clamped to 0.

**Testing performed**
- Widget tests: swipe in both directions, limits, a short drag does
  nothing; scroll offset unchanged during and after loading (fails on the
  old code: 0 instead of 150).
- New integration test on the real Linux build
  (`integration_test/insights_swipe_test.dart`): swipe back and forward
  with the list scrolled; label and offset as expected.

## 2026-11-13 – F-Droid preparation, version 0.2.0

**Requested**: publish on F-Droid; the developer left the choices to the
assistant.

**Work completed** (D52): GPL-3.0-or-later license; app ID
`io.github.puzzle4286svg.lifestring`; fastlane store listing with a 512 px
icon from the icon script; fdroiddata recipe draft in `fdroid/`; README
release and license sections; version 0.2.0+3.

**Problems and solutions**
- package:sqlite3's build hook downloads a prebuilt SQLite for every target,
  Android included, which F-Droid does not accept. The recipe switches it to
  the system library (Android never loads it; sqflite uses the platform's
  SQLite).
- Release builds were signed with the debug key; the recipe removes that
  line so F-Droid receives an unsigned APK.

**Testing performed**
- Full test suite (275) and analyze after the ID change.
- Clean copy built with the recipe's prebuild and build commands: package
  `io.github.puzzle4286svg.lifestring` 0.2.0 (3), unsigned, no SQLite
  library, native libraries only from Flutter and package:jni.
- Not yet run on the phone (disconnected) or through fdroidserver itself.

## 2026-11-13 – Signed GitHub releases

**Requested**: F-Droid declined (under 3 months old, no unique features);
publish installable releases on GitHub instead.

**Work completed** (D53): release keystore and `key.properties` (outside
git); release signing in `build.gradle.kts`; README install section;
v0.2.0 GitHub release with per-ABI APKs and SHA256SUMS.

**Testing performed**
- Clean copy built the F-Droid way (no key.properties, recipe `sed`):
  arm64 APK unsigned, as F-Droid expects.
- Signed build: all APKs verify with apksigner against the new certificate;
  version codes 1003, 2003, 4003.
- Not installed on the phone (an install over the old debug-signed build
  needs an uninstall first, or a JSON backup to move data).

## 2026-11-13 – Activity descriptions

**Requested**: a text field to define once what each activity is for, to
look up later when unsure where a part of the day belongs.

**Work completed** (D54): schema v6 `activities.description`; editor field
"What it covers (optional)"; "Which activity?" sheet, opened by swiping
up on the grid (a button above the grid was tried first and dropped to keep
the main screen clean); one-time hint; backup format column and v5 row
upgrade. Debug builds install as "Lifestring Dev" (D55).

**Testing performed**
- Migration v5 -> v6; service trims, clears on blank, refuses over 300
  characters; backup round trip and restore of a v5 backup; widget test
  for editing, the guide and switching from it. Editor tests now scroll to
  Save (the sheet is taller). Affected test files and analyze pass.
- Installed as Lifestring Dev on the phone; the released app untouched.
  Gesture not yet tried by hand there.

## 2026-11-13 – Landscape fix, collapsible editor sections

**Requested**: fix the overflow when the phone is turned, check every
screen; fold the editor's colours and icons to one row, opened by tapping
their label. Release together with the descriptions as 0.3.0 (not yet).

**Work completed** (D56, D57): landscape main screen layout; landscape
overflow test for every screen and sheet; `_ExpandableWrap` in the
activity editor.

**Testing performed**
- Landscape test fails on the old main screen (20 px overflow) and passes
  now; no other screen overflowed.
- Widget test at phone size: one row closed, everything open, the chosen
  icon stays visible after closing, colours fold the same way.
- `test/screens` and analyze pass. Installed as Lifestring Dev on the
  phone; not yet checked by hand.

## 2026-11-13 – 0.3.1: swipe down closes "Which activity?"

**Requested**: close the sheet by swiping down on the list, not only on the
handle.

**Work completed** (D54): `_PullDownToClose` around the list; version
0.3.1+5 with changelogs.

**Testing performed**
- Widget tests: a small drag keeps it open, a swipe or fling closes it
  without switching; with eight activities in landscape, a pull scrolls
  back to the top first and the next one closes. `test/screens` and
  analyze pass.
- Phone no longer available. Checked on the real Linux app instead:
  new integration test (touch and mouse) passes; mouse drag enabled for
  lists (D58). `test/screens`, `test/widgets` and analyze pass.

## 2026-11-13 – Styles: Flat, Neon, Grayscale, B&W

**Requested**: styles like the appearance modes, with icons, in the order
Flat, Neon, Grayscale, pure black and white; how many distinct looks there
are. Developer chose: the whole app turns grey, activities included; four
styles; icon above the label so "Grayscale" fits.

**Work completed** (D59): `AppStyle` setting (migrates `neon`); themes;
whole-app grey filter; home widget tiles grey; Style selector; hints that
the accent is unused and Dark = Black in B&W.

**Testing performed**
- Theme tests (grey schemes, accent ignored, B&W pure, Dark = Black in B&W,
  glow only in Neon); settings round trip and Neon migration; widget tests
  for the filter (screens and sheets) and the selector; widget tile pixels
  grey. All 292 tests and analyze pass.
- Screenshots of every style in Light and Dark from the real Linux app
  (scratch integration test, not kept): first inline layout cut
  "Grayscale" off; the stacked layout fits.
- Revised B&W to pure black and white: a threshold cut at mid-grey made
  light colours vanish; the cut near the background plus outline tiles and
  untinted entry strips is readable. Screenshots of every tab, the editor
  and "Which activity?" in Light and Dark from the real Linux app
  (scratch test, not kept). All 295 tests and analyze pass.
- B&W removed again at the developer's request: Flat, Neon and Grayscale
  are enough. All 292 tests and analyze pass.

## 2026-11-13 – Grayscale launcher icon

**Requested**: a grey launcher icon to go with the Grayscale style.

**Work completed** (D60): grayscale variant in the icon generator (Neon
and Flat outputs unchanged); `.IconGrayscale` alias; `AppIconChoice`.

**Testing performed**
- App icon section test: three options, Grayscale can be chosen. All tests
  and analyze pass. Debug APK built; its manifest has the new alias,
  disabled by default.
- Not tried on a phone (none available); switching uses the same code as
  Flat.

## 2026-11-23 – 0.5.0: totals up to years; Daily timeline

**Requested**: totals as `y m w d h m`; a scrollable timeline of every day
in Insights; then the Insights period selector there, a whole year on one
screen, synced selection, same line size for Day/Week/Month, no Neon glow.

**Work completed**
- `formatTotal`: years/months/weeks/days/hours/minutes (`mo` for months),
  zero units dropped; `shortDuration` now uses it.
- Daily timeline (D61): `DayStripsPage`, `DayStripsChart`, shared
  `PeriodSelector`/`PeriodSwipe` (moved out of `InsightsScreen`), period
  in a `ValueNotifier` owned by `AppShell`.
- Found on the phone: guide lines off on 19–25 Oct and in March. Cause:
  lines scaled to the real day length on DST days while the axis is a
  fixed 24 h. Fixed by placing everything by wall-clock time.
- Found on the phone: Year ran under the navigation bar; body now in a
  bottom `SafeArea`.

**Testing performed**
- Duration format, day strip (incl. every 2026 DST day, Europe/Berlin),
  goal bars, day timeline, app, landscape and History-jump tests pass.
- On the phone (dev build): Day, Week (19–25 Oct), Year, Neon style, and
  the period carried back to Insights.

## 2026-11-28 – 0.6.0: Widget timer; widget setup tiles

**Requested**: a Settings toggle for a timer on the widget; empty widget
tiles; tapping an empty tile sets up that slot; tiles sized to the widget
but no taller than the app's; Settings grouped under Theme and
Home-screen with distinct headings.

**Work completed**
- Widget timer (D62): two Chronometers (session, today's total) styled like
  the app's timer, Neon glow via generated shadow variants
  (`tool/generate_widget_glow.py`), midnight and clock-change redraws.
- Empty tiles open "Set up activity" via `timetracker://setup?position=N`;
  the background tap does nothing.
- The provider reports the widget size; tiles fill each slot, capped at
  70 dp.
- Settings: `SettingsHeading` / `SettingsSubheading`.

**Testing performed**
- 312 tests pass, including every setting surviving backup and restore.
- On the FP5 and the emulator: timers in step, Flat/Neon, setup from a
  running and a cold-started app, tiles at both launchers' sizes.

## 2026-11-28 – 0.6.1: tiles per widget size

**Requested**: the released app's widget squeezed its bottom row while
the dev one did not; tiles at the bottom of a tall widget.

**Work completed**
- Cause: the released app also had two widgets in a lock-screen widget
  app; all shared tiles drawn for the first widget's size. Each widget now
  reports its size (`widget_sizes`), tiles are drawn per distinct size and
  each widget shows its own (D62).
- Widget root gravity bottom.

**Testing performed**
- 313 tests pass. On the FP5 (release build, three widgets): equal rows.

## 2026-11-29 – 0.6.2: block icon; "None" shows the letter

**Requested**: the "no icon" symbol as an icon of its own; "None" shows
the name's first letter, as the tile does.

**Work completed**
- `block` (Icons.block) added to `activityIcons`; "None" previews the
  first letter of the name as it is typed (D45).
- Also released: the widget timer's bottom-edge alignment fix.

**Testing performed**
- 313 tests pass. Debug build installed on the FP5.
