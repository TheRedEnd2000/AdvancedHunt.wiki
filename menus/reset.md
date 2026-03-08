# Reset Menu

The reset menu configures a collection's player progress reset schedule.

## Important Distinction

This menu does not control when a collection is available.

- Availability is handled by ACT rules in the [Requirements menu](requirements).
- Reset rules decide when stored player progress for the collection is cleared.

## Access

Open a collection in the [Collection menu](collection), then open its reset editor.

## What The Modern Reset System Does

- Stores a per-collection progress reset schedule
- Reuses cron-style editing instead of separate year, month, day counters
- Lets admins clear or replace the schedule

## Good Uses

- Weekly competitive hunts
- Seasonal events with recurring score resets
- Monthly server-wide treasure races

## Planning Advice

- Keep ACT availability and progress reset rules aligned.
- Avoid resetting progress in the middle of an active event window unless that is the intended design.
