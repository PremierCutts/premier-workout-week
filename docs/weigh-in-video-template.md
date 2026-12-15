# Weekly weigh-in video template (standard, locked in by Carlos Dec 15, 2026)

This is the standard format for every future weekly weigh-in video. First made Dec 14, 2026 (Dec 8 vs Dec 14 comparison, 2 min 47 s, am_michael voiceover reading all 13 metrics, a sound per number, purple-teal palette, no orange, numbers checked against the scale). Reference spec only: it does not change goals, program, calorie math or brand colors.

## 5. Source and approval rule (read first)
- Data comes only from the `entries` list in `body.json` in GitHub repo PremierCutts/premier-workout-week (format in the README section "For Claude/Grok: adding a weigh-in"). If an earlier reading from the app log is used to fill a gap, label it on screen as from the app log.
- Use Carlos's numbers exactly as stored. Never compute, round or invent a missing value. Show "—" and say "no earlier reading".
- Nothing is published, uploaded, posted publicly or paid for without Carlos's approval in his own words. Renders stay local and get posted in his chat.

## 1. Before-and-current comparison video
- Before = the earliest entry (or the earlier week's entry) with full scale numbers. Current = the latest entry. State both dates on screen.
- Easy to read: big numbers, one or two metrics per screen, before on the left and current on the right, with the change shown in a pill. Large type, readable on a phone.
- Cover every metric present: weight, BMI, body fat %, visceral fat, metabolic age, fat-free body weight, subcutaneous fat %, body water %, skeletal muscle %, bone mass, BMR, muscle mass, protein %.
- Headline callout: the weight change.
- Close: current weight, goal weight, and a short footnote on the data source.
- Sound effects throughout, original or synthesized only: each number and fact lands with its own short sound. Duck effects under the voice. Final mix about −16 LUFS.
- Change-pill colors: teal-green for positive, magenta for negative, steel gray for no change. Never orange or amber.
- Voiceover, for every metric:
  1. Read both numbers exactly as shown.
  2. Explain in one plain sentence what the metric means.
  3. Say whether the change is positive or negative for Carlos's goal (about 185 lb at about 10% body fat while keeping muscle). Weight down, body fat down, visceral or subcutaneous fat down, and muscle or skeletal muscle up are positive. Muscle mass down is negative. No change gets said plainly.
  4. Close with: smart-scale numbers are estimates, so the weekly trend matters more than one reading.
- Run the QA contact sheet: every number matches the entries, no orange, nothing cut off.

## 2. Voice
- Natural-sounding voice. Use the newest natural voice from the Dec 13–14 workout-app demo clip work: Kokoro-82M, voice am_michael, speed 0.9 (run locally, no paid API). The setup is in /workspace/los-dayb-render/ build scripts. If a newer approved natural voice is recorded later in docs/video-prompt-guide.md, use that instead.

## 3. Premier Cutts motion-graphics style
- Black background, purple light from the left, teal light from the right, chrome highlights on metal elements, clean white sans-serif type. No amber or orange.
- Beats in order: hero reveal, side-by-side, feature callout, ring transition, lineup, close.
- Tight timing, with each fact landing on its own short sound.
- Style guide: /workspace/premier-reviewer-mg/premier-cutts-style-from-reference.md. Treat the examples as the floor, not the ceiling. Use only Carlos's own numbers, names and logos (assets/logos-dec9/).

## 4. Week-to-week graph
- Panels for weight, BMI, body fat % and muscle mass over time, with dates on the x-axis and each point's value labeled. Add other metrics if asked.
- Dark background with cyan, magenta and purple lines. No orange.
- Leave gaps for missing readings (no interpolating), and footnote any data that came from outside body.json.
- Post the image in Carlos's chat. Local file under /workspace/gym-trainer-bot/charts/.
