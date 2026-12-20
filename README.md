# Premier Workout Week

## Latest Weigh-In Video

Dec 8 vs Dec 14, 2026, 2:47

[Watch the Dec 8 vs Dec 14 weigh-in video](weigh-in-videos/weighin-2026-12-08-vs-2026-12-14.mp4)

[Raw video (fallback)](weigh-in-videos/weighin-2026-12-08-vs-2026-12-14.mp4?raw=true)

<video src="https://github.com/PremierCutts/premier-workout-week/raw/main/weigh-in-videos/weighin-2026-12-08-vs-2026-12-14.mp4" controls width="640"></video>

Carlos's workout calendar, hosted on GitHub Pages.

## How updates work
- `index.html` is the app. It runs fully on the phone; logs stay on the phone.
- `plan.json` is the weekly plan. When `version` changes, the app loads the new plan once the next time it opens, and shows "New plan loaded".
- `videos/` holds the per-move demo clips (vertical MP4, H.264) and a `.mp4.js` backup copy of each.

## For Grok: updating the plan
Edit only `plan.json` (and add clips beside it). Keep this shape:

```json
{
  "version": "2026-12-20-1",
  "updated": "Dec 20, 2026",
  "program": "Program #1",
  "days": [
    { "day": "Monday", "focus": "Day A – chest & triceps", "rest": false,
      "exercises": [
        { "name": "Seated dumbbell squeeze press (on a chair)", "sets": 3, "reps": "10-15",
          "note": "20-25 lb each · RPE 7 · rest 90 s",
          "video": "videos/seated-squeeze-press.mp4" }
      ] },
    { "day": "Wednesday", "focus": "Rest day", "rest": true, "exercises": [] }
  ]
}
```

Rules:
- Always change `version` (date plus a number) or the phone ignores the update.
- List all 7 days. Rest days: `"rest": true` with no exercises.
- Equipment: dial dumbbells 5–25 lb per hand in 2.5 lb steps, and a chair. Standing or seated only. No floor exercises, bench, barbell, machines or cables.
- Keep the `note` format: "20-25 lb each · RPE 7 · rest 90 s".
- New clip: upload it into `videos/` with a lowercase-hyphen name, then set that exercise's `"video"` to `videos/<name>.mp4`. Every `"video"` path starts with `videos/`.
- Never put passwords, tokens or keys in this repo. It is public.

## For Claude/Grok: adding a weigh-in
When Carlos sends a scale screenshot, add ONE new entry to the end of `entries` in `body.json`. Never edit or delete old entries. Commit message: `Weigh-in YYYY-MM-DD`.

```json
{ "date": "2026-12-14", "time": "07:04", "weight": 220.1, "unit": "lb",
  "bmi": 32.6, "bf": 19.7, "vf": 14, "age": 48, "ffw": 176.7, "sub": 15.8,
  "water": 57.9, "skm": 51.8, "bone": 8.8, "bmr": 2041, "mm": 167.7, "prot": 18.2 }
```

Keys: bmi = BMI · bf = Body Fat % · vf = Visceral Fat · age = Metabolic Age · ffw = Fat-Free Body Weight (lb) · sub = Subcutaneous Fat % · water = Body Water % · skm = Skeletal Muscles % · bone = Bone Mass (lb) · bmr = BMR (kcal) · mm = Muscle Mass (lb) · prot = Protein %.
- `date` is the day of the weigh-in (YYYY-MM-DD); `time` is the time shown on the scale (24-hour HH:MM). Use today's date if the screenshot shows none.
- Numbers exactly as shown; leave out any number not in the screenshot. Keep the file valid JSON.
- The app picks up new entries the next time it opens and shows "New weigh-in added". One entry per day: a second entry for the same day replaces the first.
