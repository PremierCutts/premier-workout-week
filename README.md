# Premier Workout Week

Carlos's workout calendar, hosted on GitHub Pages.

## How updates work
- `index.html` is the app. It runs fully on the phone; logs stay on the phone.
- `plan.json` is the weekly plan. When `version` changes, the app loads the new plan once the next time it opens, and shows "New plan loaded".
- `videos/` holds the per-move demo clips (vertical MP4, H.264) and a `.mp4.js` backup copy of each.

## For Grok: updating the plan
Edit only `plan.json` (and add clips beside it). Keep this shape:

```json
{
  "version": "2026-12-11-1",
  "updated": "Dec 11, 2026",
  "program": "Program #1",
  "days": [
    { "day": "Monday", "focus": "Day A – chest & triceps", "rest": false,
      "exercises": [
        { "name": "Neutral-grip dumbbell floor press", "sets": 3, "reps": "10-15",
          "note": "20-25 lb each · RPE 7 · rest 90 s",
          "video": "videos/neutral-grip-floor-press.mp4" }
      ] },
    { "day": "Wednesday", "focus": "Rest day", "rest": true, "exercises": [] }
  ]
}
```

Rules:
- Always change `version` (date plus a number) or the phone ignores the update.
- List all 7 days. Rest days: `"rest": true` with no exercises.
- Equipment: dial dumbbells 5–25 lb per hand in 2.5 lb steps, bodyweight, a chair, push-up bars, floor. No bench, barbell, machines or cables.
- Keep the `note` format: "20-25 lb each · RPE 7 · rest 90 s".
- New clip: upload it into `videos/` with a lowercase-hyphen name, then set that exercise's `"video"` to `videos/<name>.mp4`. Every `"video"` path starts with `videos/`.
- Never put passwords, tokens, keys or body stats (weight, body fat, scale readings) in this repo. It is public; weigh-ins stay on the phone.
