# PPL Workout (PWA), version 10.0

Installable, offline-capable workout and walk tracker for Android (Samsung Galaxy S24).

## What changed in 10.0
- The plan is now four days, **Push A / Pull A / Push B / Pull B**, with a little leg work at the end
  of each instead of a leg day.
- A **Home** screen with the four days, Go for a Walk, Summary and Settings, and a **Home** button
  at the top left of every other screen. Android's back gesture also returns to Home.
- **Go for a Walk**: Treadmill or Outside, with heart rate, a live total for each heart rate zone,
  and (outside) your route and distance from GPS.
- **Rest times by size of lift**: 3:00 for big lifts, 2:00 for arms and flies, 1:30 for small
  moves. Change them in Settings.
- Each card shows the rep range to aim for, and a warm-up set only where the plan has one.
- Weights, reps, machine choices, heart rate zones, the Google Sheets link and saved workouts all
  carry over from 9.x. Workouts saved as Push / Pull / Legs stay in Summary under those names.

## Files
- `index.html` — the app
- `manifest.json` — tells Android this is an installable app (name, icon, colors)
- `sw.js` — service worker that caches the app so it opens with no signal
- `icons/`, `fonts/` — home-screen icons and the number font

## Putting it online
PWAs can only be installed from an `https://` address, so the folder needs to be hosted.

**Updating the site you already have (Netlify):** open your site in Netlify, go to **Deploys**, and
drag this `ppl-pwa` folder itself onto the page. The address stays the same. Then on the phone open
the app, go to **Settings**, and tap **Check for update** (in 9.x it is at the top of the Info tab).

**First time:** go to https://app.netlify.com/drop, drag this folder onto the page, and copy the
`https://....netlify.app` address. Open it on the phone and choose **Install app** (Chrome: ⋮ menu;
Samsung Internet: ☰ menu → Add page to → Home screen). An Install button also appears on Home once
the browser confirms the site qualifies.

## Home
- **This week** shows Monday to Sunday: a tick for a day with a saved workout, a walker for a day
  with only a walk, and a yellow ring around today.
- **Up next** is the day after the last one you saved, in the order Push A, Pull A, Push B, Pull B.
  That tile is green. It is only a suggestion: tap any day.
- Each tile shows when you last did that day.
- If a day is in progress, paused, or was never saved, a yellow card at the top offers
  Continue / Pause / Resume / Save.

## The plan
The exercise lists are near the top of the script in `index.html` (`exercises`). Each entry can take:
- `sets: 2` — two working sets with their own weight and reps
- `reps: [8, 10]` — the rep range shown as the target; `per: 'side'` or `'leg'` for one-sided work
- `rest: 'big' | 'mid' | 'small'` — which rest time its Rest button starts
- `warmup: 0.6` — shows one warm-up set of 8 at 60% of the Set 1 weight, rounded to a weight you
  can set; `warmupText` for a warm-up that isn't a weight (split squats: 6 reps, bodyweight)
- `assist: true` — the number is counterweight (assisted pull-ups): the card says **Assist**, the
  warm-up adds assist instead of removing weight, and no estimated 1RM is sent to the sheet
- `machines: [...]` — adds a machine picker to the card (see Machines)
- `step`, `unit`, `sizes`, `defaultWeight` — 2.5 lb steps, kettlebell or dumbbell sizes, and the
  starting weight for an exercise you haven't done yet

An exercise's `id` is also where its weight and reps are stored, so keep the id if you only rename
it. **Seated Leg Curls** are on Pull A and Push B and share one weight.

Starting weights for the exercises that are new in 10.0 are the low end of the plan's range. Set
them on your first time through.

## Machines
`MACHINES` near the top of the script lists the machines at your gym. Cable exercises pick from the
three cable machines; Machine Triceps Pushdown picks Triceps Press or Triceps Extension. Tap the
machine name at the top of the card to switch.
- Freemotion Dual Cable Cross: 3, 7, 10 ... 80 lbs, as printed on the stack
- Dual Adjustable Pulley: 2.5 to 100 lbs in 2.5 lb steps (5 lb plates + 2.5 lb slider);
  weights that need the slider show e.g. "47.5 + slider" under the number
- Adjustable Cable Crossover: 5 ... 35 in 5s, then 42.5 ... 95 in 7.5s (no slider)
- Triceps Press, Triceps Extension: 5 lb steps

All three stacks are labelled with the resistance **at the handle**, so the numbers are comparable
between machines. The Freemotion label rounds its 1.5 kg plates to whole pounds; the app shows the
exact value under the weight ("26.5 at handle"). Each exercise keeps one weight: switch machines and
it converts to the nearest pin on the new machine, reps unchanged. The machine and the at-the-handle
weight are saved with every set and go to Google Sheets.

## Rest timer
Every exercise has a **Rest** button showing its time. It opens a full-screen countdown:
- −1:00 / +1:00 change the time left; the circle in the middle restarts that exercise's rest; pause
  is under the time.
- The down-arrow (or Android's back gesture) minimizes it so you can log your set. Every Rest button
  then shows the countdown; tap one to bring the timer back. The X stops the timer.
- At 0:00 the phone buzzes and beeps, and the screen shows how long you've gone over.
- **Settings → Rest times** changes the three times in 15-second steps (0:30 to 10:00). The
  defaults are `REST_DEFAULTS` at the top of the script.

Which exercises use which time: **Big lifts (3:00)** presses, rows, pulldowns, pull-ups, leg press,
split squats. **Arms and flies (2:00)** flies, triceps, curls, leg curls. **Small moves (1:30)**
lateral raises, reverse fly, face pulls, calves, abs, Pallof press.

## Heart rate
Tap the heart at the right of the top bar and pick your Polar strap (any standard Bluetooth heart
rate strap works). While recording, the top bar shows your heart rate and the heart takes your
current zone's color (grey below Zone 1). It blinks with "--" if the signal drops, and reconnects by
itself. **Settings → Show live heart rate** turns the number off.
- The screen stays on while recording, because phones pause Bluetooth for web apps when the screen
  is off.
- **Save workout** stops recording and opens the summary image: average and max heart rate, the
  zone chart, duration and time in each zone. Share it or save it to the phone.
- **Settings → Heart rate zones** sets where each zone starts.

## Go for a Walk
Choose **Treadmill** or **Outside**, connect the strap if you want heart rate (tap Connect, or the
heart in the top bar), and tap **Start walk**.
- **Both**: time, heart rate, and a live total of the time spent in each zone (Below, Zone 1–5),
  with the zone you are in now highlighted. Pause and Resume stop and restart the clock.
- **Outside**: your route is drawn as you go, with distance and pace. The route is a line on a
  grid, not a street map, so it needs no signal.
- **Treadmill**: the app can't measure distance, so Finish asks for the number from the treadmill.
  Leave it empty to save without a distance.
- **Finish** → **Save walk** stores it, sends it to Google Sheets, and opens its summary image.
  **Keep walking** carries on; **Discard** throws it away.

**The screen has to stay on.** A web app only gets GPS and Bluetooth while it is on screen, so the
app keeps the screen awake for the whole walk. If you switch to another app or turn the screen off,
the clock keeps running but nothing is measured until you come back; the route then joins up in a
straight line.

**Lock for pocket** (Outside): with the switch on, the walk starts with a black lock screen that
shows the time, distance and heart rate and ignores every touch and the back gesture. Drag the green
button to the right to unlock. The padlock button locks it again.

**If Android closes the app mid-walk**, reopen it: Home shows the walk as Paused. Tap it and press
Resume (and the heart, to reconnect the strap), or Finish to save what you had.

How distance is measured: GPS fixes vaguer than about 115 ft are ignored, positions are smoothed,
and movement only counts once you are 16 ft from the last counted point, so standing still adds
nothing. Jumps that are too fast to be walking are skipped. Expect it to be within a few percent of
a watch, and a little short on a route with many sharp corners. The app can't count steps.

## Summary
Every saved workout and walk, newest first, with filters for Workouts and Walks and totals for the
last 7 days. Tap one for its summary image. Below the list, **Weights on the cards now** shows what
each day is currently set to.

## Pausing a workout (finishing later the same day)
Sets save as you tap, so leaving mid-workout loses nothing. To leave cleanly, tap **Pause** on the
Finish screen or on the yellow card on Home. That stops the strap (keeping what it recorded),
remembers the exercise, and lets the screen sleep. When you're back, **Resume** on Home opens that
exercise and reconnects the strap. Save at the end as usual; the heart rate summary merges both
sessions.

## Saving and Google Sheets
After the last exercise of a day, swipe once more to **Finish workout** and tap **Save workout**. It
stores the day on the phone (one entry per date and day; saving again replaces it) and sends it to
Google Sheets if connected. Without signal it waits and sends later. Save before bumping weights for
next time.

To connect or update the sheet, follow `google-sheets-setup/SETUP.md`. That folder is not part of
the app, so it doesn't get uploaded with it. **Walks need the v10 script**: until it is in your
sheet, workouts keep sending as before and walks wait on the phone (Settings → Google Sheets says so).

## Updating the app later
Edit `index.html`, then bump the version in two places, keeping the numbers identical: the
`Version 10.0` line near the end of the Settings screen in `index.html` and `CACHE` in `sw.js`
(`ppl-workout-v10.0`). Count up in tenths (10.1, 10.2 ...) and go to 11.0 after 10.9, not 10.10.
Re-upload. **Settings → Check for update** reads the server's `sw.js`, and if that is newer than the
app on the phone, installs it and reloads.
