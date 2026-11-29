# Coral Tracker: data model today

What the Coral Tracker records as it is built today, inside the main FunDive
application ([github.com/fundive/fundive](https://github.com/fundive/fundive)),
where each record is a coral survey (`coral_surveys`). Every shop that runs
FunDive has these tables in its own database. Nothing has moved to this
repository's central database yet; see [roadmap.md](roadmap.md).

FunDive documentation:
[coral-surveys.md](https://github.com/fundive/fundive/blob/main/docs/coral-surveys.md)
(also at [fundive.github.io/fundive](https://fundive.github.io/fundive/)).
Migration: `20260822000000_coral_surveys`.

## The method

Surveys use the [CoralWatch Coral Health Chart](https://coralwatch.org): four
hue columns (B, C, D, E) and six levels from 1 (bleached) to 6 (fully
pigmented). The diver holds the chart against a colony and records the palest
and darkest matching shade. Using the published chart keeps the records
comparable with existing volunteer data.

Colonies are recorded by **growth form**, as the CoralWatch method does, not by
species.

## `coral_surveys`: one per diver, site and day

| Column | Type | Notes |
| --- | --- | --- |
| `id` | uuid | Primary key |
| `diver_id` | uuid → `auth.users` | |
| `site_id` | uuid → `dive_sites` | `ON DELETE RESTRICT` |
| `surveyed_on` | date | |
| `surveyed_at` | time | Optional time of day; chart matching depends on light |
| `depth_m` | numeric(4,1) | Optional, 0–100 |
| `water_temp_c` | numeric(4,1) | Optional, −2 to 40 |
| `survey_method` | text | `random`, `transect` or `quadrat` |
| `transect_length_m` | numeric(5,1) | Optional |
| `notes` | text | |
| `status` | text | `pending`, `approved`, `rejected` |
| `approved_by`, `approved_at`, `staff_notes` | | Set when staff rule on it |

One survey per `(site_id, surveyed_on, diver_id)`: a second submission for the
same site and day is a revision.

## `coral_survey_colonies`: one per colony

| Column | Notes |
| --- | --- |
| `survey_id` | The survey; colonies are deleted with it |
| `ordinal` | Position in the survey, 1–100 |
| `coral_type` | Growth form: `branching`, `boulder`, `plate`, `soft` |
| `lightest_hue`, `lightest_level`, `darkest_hue`, `darkest_level` | Chart readings; hue B–E, level 1–6; the darkest level may not be paler than the lightest |
| `diameter_cm` | Optional |

## Writes and reads

Signed-in users may only read both tables. Writes go through `SECURITY DEFINER`
functions:

| Function | Who | What |
| --- | --- | --- |
| `submit_coral_survey` | any signed-in diver | Files a pending survey or revises the caller's own one for that site and day. Refuses a future date, an empty colony list, more than 100 colonies, and a survey staff have already ruled on. A revision replaces the colony list |
| `coral_surveys_in_range` | any signed-in diver | Approved surveys over a date range, colonies included |
| `coral_pending_surveys` | staff and admins | The review queue |
| `moderate_coral_survey` | staff and admins | Approves or rejects, with an optional note |

Row-level security: a diver reads their own surveys (any status) and every
approved survey; staff and admins read all of them; colonies follow their
survey.

Derived figures (a colony's score as the midpoint of its palest and darkest
level, whether it counts as bleached, per-survey summaries) are computed in
FunDive's `src/lib/coral-survey.ts`, so the page and any later analysis use the
same numbers.

## Turning it on and off

A shop includes the Coral Tracker with `features.coralTracker` in its
`fundive.config.ts` (on unless set to `false`). The flag and the rename from
"coral surveys" are on FunDive branch `modular-ocean-features`
([pull request #1](https://github.com/fundive/fundive/pull/1)), not yet merged.
