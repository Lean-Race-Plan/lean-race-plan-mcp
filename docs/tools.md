# Tools

The server exposes 15 tools. Read tools carry `readOnlyHint: true`; tools that can remove
data carry `destructiveHint: true`. All dates are `YYYY-MM-DD`.

Your AI is instructed to read the current state first and to confirm every change with you
before it writes.

- [Training plan](#training-plan): `get_planned_workouts`, `plan_workouts`, `update_workout`
- [Rides](#rides): `get_recent_activities`, `get_activity`, `log_rpe`, `set_activity_tss`
- [Fitness](#fitness): `get_training_load`, `get_athlete_profile`
- [Weight & fuelling](#weight--fuelling): `get_weight_goal`, `set_weight_goal`,
  `get_calorie_targets`, `set_calorie_target`, `log_weight`, `get_weight_trend`

---

## Training plan

### `get_planned_workouts` · read

The planned workouts for a date range. Per workout: id, date, type, title, duration, target
TSS, zones and watts, interval blocks, status and description.

| Parameter | Type | Description |
|---|---|---|
| `from` | string | Start date. Default: today |
| `to` | string | End date, inclusive. Default: `from` + 13 days |

> *"What's on my plan for the next two weeks?"*

### `plan_workouts` · write

Add one or more workouts to the agenda: a single day, a week or a whole block (up to 60
workouts per call). Added workouts are marked as coach-adjusted in the app, and target watts,
calories, carbs and TSS are derived from your FTP and weight.

This tool **adds**. To lay down a complete period, pass `replace_from`/`replace_to`: every
workout in that range that is still `planned` is cleared first. Without them, an existing
workout on the same day stays as a second session.

| Parameter | Type | Description |
|---|---|---|
| `workouts` | array, required | Workouts to add (see below) |
| `replace_from` | string | Clear planned workouts from this date |
| `replace_to` | string | …through this date, inclusive |

Each workout:

| Field | Type | Description |
|---|---|---|
| `date` | string, required | Day of the workout |
| `type` | string, required | `endurance`, `tempo`, `interval`, `recovery`, `rest`, `race`, `test`, `other` or `strength` |
| `title` | string, required | Short title, e.g. `VO2max 5x4min` |
| `duration_min` | number | Duration in minutes |
| `target_tss` | number | Planned TSS |
| `target_zones` | string | E.g. `Z2` or `Z5 106-115% FTP` |
| `description` | string | Execution, including wattages and fuelling |
| `intervals` | array | The structure as blocks (see [Interval blocks](#interval-blocks)) |

Use `strength` for gym, strength or core work: it gets no power structure and 0 planned
TSS. `other` is still treated as a ride.

> *"Plan a three-week build toward my race on 14 March. Max 1 hour on weekdays."*

### `update_workout` · write

Change one workout (generated or added by the AI): set its status, move it, edit it or delete
it. Get the `id` from `get_planned_workouts`.

Changing `type`, `duration_min` or `target_zones` reshapes the workout: the structure is
rebuilt and watts, calories, carbs and TSS are recomputed. Sending `intervals` replaces the
structure exactly; an invalid set returns an error and changes nothing.

| Parameter | Type | Description |
|---|---|---|
| `id` | number, required | Workout id |
| `status` | string | `planned`, `done`, `skipped` or `adjusted` |
| `date` | string | Move to this date |
| `type` | string | New workout type (same values as above) |
| `title` | string | New title |
| `duration_min` | number | New duration |
| `target_tss` | number | New planned TSS |
| `target_zones` | string | New zones |
| `description` | string | New description |
| `intervals` | array | New structure (see [Interval blocks](#interval-blocks)) |
| `delete` | boolean | `true` deletes the workout |

> *"I skipped Tuesday. Move the intervals to Thursday and make Thursday's ride easy instead."*

### Interval blocks

`intervals` is an ordered list of blocks. A block is either a **step** (a duration and a
target) or a **repeat group** (`repeat` plus nested `intervals`), which can nest further for
sets like 3 × 12 × (30 s on / 30 s off).

| Field | Description |
|---|---|
| `label` | E.g. `Surge`, `Recovery` |
| `duration_min` / `duration_sec` | Step length; seconds win over minutes |
| `zone` | Power zone 1–7; watts follow from your FTP |
| `pct_ftp_min` / `pct_ftp_max` | Target as % of FTP, e.g. `88`–`94` |
| `watts_min` / `watts_max` | Fixed wattage, only when that number is the point |
| `intensity` | `warmup`, `work` (default), `steady`, `interval`, `rest`, `recovery`, `cooldown` |
| `repeat` | Turns the block into a repeat group |
| `intervals` | The blocks inside a repeat group |

Zone and %FTP targets stay anchored to your FTP: when your FTP changes, the watts of future
workouts are recomputed. The summed block duration becomes the workout's duration. Warm-up,
recoveries and cool-down may omit a target and get an easy Z1 band.

Example, 3 × 12 min sweet spot:

```json
[
  { "label": "Warm-up", "duration_min": 15, "intensity": "warmup" },
  {
    "repeat": 3,
    "intervals": [
      { "label": "Sweet spot", "duration_min": 12, "pct_ftp_min": 88, "pct_ftp_max": 94 },
      { "label": "Easy", "duration_min": 4, "intensity": "rest" }
    ]
  },
  { "label": "Cool-down", "duration_min": 10, "intensity": "cooldown" }
]
```

---

## Rides

### `get_recent_activities` · read

Completed activities synced from Strava, with power, heart rate, TSS and IF, NP, best
20 minutes, decoupling and efficiency factor. Every row carries a `strava_id` for
`get_activity`, `log_rpe` and `set_activity_tss`.

`tss_source` says where the TSS comes from: `manual` (set by you), `power` (power meter),
`heart_rate` (Strava Relative Effort), `rpe` (duration × logged RPE) or `estimate` (no power,
heart rate or RPE; `tss_basis` then says what the estimate assumed).

| Parameter | Type | Description |
|---|---|---|
| `days` | number | Look-back window, 1–365. Default: 28 |
| `from` | string | Start date; overrides `days` |
| `to` | string | End date, inclusive. Default: today |

> *"How did last week's training go compared to the plan?"*

### `get_activity` · read

One activity in full: the summary (duration, distance, elevation, power, heart rate,
cadence, TSS/IF) plus the computed analysis: normalized power, best 5 s / 1 min / 5 min /
20 min, time in zone, aerobic decoupling and efficiency factor. NP, IF and TSS use the FTP
that applied on the ride date.

| Parameter | Type | Description |
|---|---|---|
| `strava_id` | number, required | From `get_recent_activities` |
| `include_raw` | boolean | Also return the raw Strava payload (laps, splits, segments; large). Default: false |
| `include_streams` | boolean | Also return downsampled power, heart rate and time series (~600 points). Default: false |

> *"Analyse Sunday's long ride. Did my heart rate drift in the last hour?"*

### `log_rpe` · write

Log how hard a ride felt, on a scale of 1–10. For a ride without a power meter or heart rate,
the TSS is then computed from duration × RPE instead of an estimate, so it counts properly in
CTL, ATL and TSB. RPE 9 is an hour at FTP; longer rides scale down. Rides with a power meter
keep their power-based TSS.

| Parameter | Type | Description |
|---|---|---|
| `strava_id` | number, required | From `get_recent_activities` |
| `rpe` | number, required | 1 (very easy) to 10 (maximal) |

> *"Saturday's MTB race had no power meter. It felt like an 8."*

### `set_activity_tss` · write

Set the TSS of an activity by hand. A manual TSS wins over power, heart rate, RPE and the
estimate until it is cleared. Meant for a concrete number or a demonstrably wrong value
(e.g. a power meter that dropped out); for a ride without power, `log_rpe` is usually better.

| Parameter | Type | Description |
|---|---|---|
| `strava_id` | number, required | From `get_recent_activities` |
| `tss` | number | 0–1000 |
| `clear` | boolean | `true` removes the manual TSS |

---

## Fitness

### `get_training_load` · read

Current CTL (fitness), ATL (fatigue) and TSB (form), weekly ramp rates and the daily series
for the last 14 days. No parameters.

> *"What's my form going into Saturday's race?"*

### `get_athlete_profile` · read

FTP, weight, height, birth year and active training goals. No parameters.

---

## Weight & fuelling

Daily calorie targets are derived from your weight goal and your planned training: hard
days are fully fuelled and the deficit goes on rest and easy days. Changing a workout moves
that day's target automatically. Use `set_weight_goal` for structural changes and
`set_calorie_target` only for one-off exceptions.

### `get_weight_goal` · read

The weight goal and the calorie plan it implies: current and target weight, target date,
remaining loss, the required daily deficit, the calorie floor and the deficit strategy. Also
returns a projection (`on_track`, `at_risk`, `not_achievable`, `reached`, `expired`,
`no_goal`) based on the training that is actually planned, including the realistic date or
reachable weight if it falls short. No parameters.

### `set_weight_goal` · write

Set or change the weight goal. The required deficit is recalculated and every future derived
calorie target follows.

| Parameter | Type | Description |
|---|---|---|
| `target_weight_kg` | number, required | 30–250 |
| `target_date` | string, required | Must be in the future |
| `start_date` | string | Default: today |
| `start_weight_kg` | number | Default: current weight |
| `deficit_strategy` | string | `training_periodized` (default for a new goal: deficit on rest and easy days) or `flat` (same cut every day) |
| `clear_all_overrides` | boolean | Also remove future one-day overrides that have a reason. Default: false |

> *"I want to be 69 kg by 1 March for my race."*

### `get_calorie_targets` · read

Daily calorie targets for a date range (max 92 days), with how each is built up: base TDEE,
the planned workout's kcal, the deficit assigned to that day and the floor. Also shows the
day's workout class, training load and what you logged.

| Parameter | Type | Description |
|---|---|---|
| `from` | string | Start date. Default: today |
| `to` | string | End date, inclusive. Default: `from` + 6 days |

> *"Why is my target so low on Wednesday?"*

### `set_calorie_target` · write

Override the calorie target for one day, or reset it. For genuine exceptions only, such as a
wedding, illness or a travel day. An override is frozen and no longer follows changes to the
plan.

| Parameter | Type | Description |
|---|---|---|
| `date` | string, required | Day to change |
| `kcal` | number | 800–10,000. Required unless `reset` |
| `notes` | string | Why this day is an exception. Required unless `reset` |
| `reset` | boolean | `true` drops the override |

### `log_weight` · write

Store a weigh-in (one per day; a second one on the same date replaces the first). The calorie
plan follows the trend rather than a single reading. Returns the stored value, the recent
trend and the verdict on your goal.

| Parameter | Type | Description |
|---|---|---|
| `weight_kg` | number, required | 30–250 |
| `date` | string | Default: today |

> *"71.4 kg this morning."*

### `get_weight_trend` · read

Weigh-in history with a 7-day average per measurement, the current 7-day average, the
fluid-filtered trend weight, the change in kg per week and the planning weight the calorie
plan uses.

| Parameter | Type | Description |
|---|---|---|
| `days` | number | Look-back window, 1–365. Default: 28 |
