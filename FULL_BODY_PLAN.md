# Full-body plan, 2–3 sessions a week (DRAFT, 30 Nov 2026)

Status: draft for Stefanus to review. Not in the app yet. Start date, gym and session length still to confirm.

Built from his own machines and current loads (P5 Wk6 log, 23–28 Nov), so the numbers carry over. Precedent: the Phase 3 "Full Body (no back) Saturday" in `LEGS + CORE : FULL BODY : HYROX.pdf`, an all-machine full-body day he already ran.

## How it runs
- Three sessions, **A → B → C**, in a rotation. Always do the next letter, whatever the weekday.
  - 3 days a week: A, B, C.
  - 2 days a week: A, B one week, then C, A the next, and so on.
- At least one rest day between lifting sessions. Hyrox counts as conditioning, not a lift day. Keep 48 h between Hyrox and session A or C (both have heavy legs).
- About 60–70 min each with the supersets. Incline walk after, when there's time.
- Loads sit a little under the 6-day split top sets, because each lift comes later in a longer session. Same double progression: hit the top of the rep range on every set, then add load.

## A: Squat · Incline · Pulldown
| # | Exercise | Sets × reps | Load |
|---|---|---|---|
| 1 | V-Squat | 4 × 8 | 105-110-115-120 |
| 2 | DB Incline Press | 3 × 8 | 26-26-26 |
| 3 | Machine Lat Pulldown | 3 × 8 | 65-70-75 |
| 4 | Seated Leg Curl | 3 × 12 | 45-50-55 |
| 5 | Cable Lateral Raise (strict) | 3 × 15 | 18.1-19.3-20.6 |
| 6a | Rope Tricep Pushdown | 2 × 12 | 49.9-49.9 |
| 6b | Bayesian Cable Curl (superset) | 2 × 12 | 22.7-27.2 |
| 7 | Cable Abs Crunch | 3 × 15 | 49.9-54.4-54.4 |

## B: Hips · Shoulder Press · Row
| # | Exercise | Sets × reps | Load |
|---|---|---|---|
| 1 | Machine Hip Thrust | 3 × 10 | 90-100-110 |
| 2 | Machine Shoulder Press | 3 × 10 | 40-45-47.5 |
| 3 | Chest-Supported Low Row | 3 × 10 | 60-65-70 |
| 4 | Leg Extension | 3 × 12 | 50-55-60 |
| 5 | Reverse Fly (machine) | 3 × 15 | 20-25-30 |
| 6a | Cable Overhead Extension | 2 × 15 | 31.8-36.6 |
| 6b | Hammer Cable Curl (superset) | 2 × 15 | 18.1-22.7 |
| 7 | Lying Leg Raise | 3 × 15 | bodyweight |

## C: Leg Press · Chest Press · Back width
| # | Exercise | Sets × reps | Load |
|---|---|---|---|
| 1 | Leg Press (low/narrow) | 3 × 10 | 110-120-130 |
| 2 | Machine Chest Press | 3 × 10 | 60-65-70 |
| 3 | Cross-Body Lat Pulldown | 3 × 12–15 | 27.2-31.8-34 |
| 4 | Abductor | 3 × 12 | 65-70-75 |
| 5 | Cable Chest Fly (deep) | 3 × 15 | 12.5-15-17.5 |
| 6 | Cable Lateral Raise + drop | 2 × 15, drop 15 | 18.1-19.3, 9.1 |
| 7 | Straight-Arm Pulldown | 2 × 12 | 31.8-31.8 |

## Weekly sets per muscle
| Muscle | 3×/wk | 2×/wk (avg) |
|---|---|---|
| Chest | 9 | ~6 |
| Back | 11 | ~7 |
| Quads | 10 | ~7 |
| Glutes/hams | 9 + squat/press | ~6 |
| Side delts | 5 | ~3–4 |
| Rear delts | 3 | ~2 |
| Biceps / triceps | 4 + compounds | ~3 |

At 3×/week this is enough to keep progressing. At 2×/week it holds muscle but won't build much, which is fine for a hold period (10–31 Dec) and not ideal for the January build.

## App placement (proposal)
Today each session type in `SESSION_META` is tied to one weekday (Mon–Sat), and the Today badge and default picker go by the weekday.
- **Small version (no redesign):** add `full_a` / `full_b` / `full_c` to `SESSION_META` and `SUGGESTED_WORKOUTS` (same `wk[]` format), and make "Today" suggest the next letter after the last logged full-body session. Exercise names stay identical, so history and sparklines carry on.
- **Redesign version (later):** a "Program" setting (6-day split / Full body 2–3×) that switches the pills, the Today logic and the plan view. Scope it with the rest of the redesign.

## Open questions
1. When does 2–3×/week start, and for how long (Bangkok? December hold? From January)?
2. Which gym: the usual FTL branch, or a hotel gym? A hotel gym needs a dumbbell-and-cable version.
3. Bangkok flight dates and whether he trains 7–9 Dec (still needed for peak week).
