# Training Log

A private workout tracker that runs in the phone browser and installs to the home screen. No account, no server, no build step: plain HTML, CSS and JavaScript.

- **Landing screen** with a greeting that uses your preferred name, your week so far and what's up next.
- **Exercise guides**: tap any exercise name (or How to) for step-by-step form, safety tips and a front/back muscle map showing main and helping muscles. Browse them all in the Coach tab.
- **Log** a 3-day full-body plan (A, B, C, each with two core moves) or build your own. Sets are prefilled from last time; tick each one when done.
- **Flexible exercises**: weight and reps, reps only, hold time, weight and time, or cardio. Add your own.
- **Swap suggestions**: when a joint is resting, a flagged exercise shows a suggested replacement with a one-line reason and a one-tap swap. The Swap sheet lists suggestions first.
- **Joint rest markers** (knee, elbow, ankle, shoulder) flag exercises and swap them automatically in new workouts. Me shows exactly which exercises in your plan would change, and a banner swaps an already-started workout in one tap.
- **Notes that help**: words like "sore knee", "shoulder tweak", "tired" or "leg press felt easy" in your journal and workout notes can suggest resting a joint, resuming it, a light walk day, or a weight change on that exercise. Nothing changes until you tap, it all stays on your device, and you can turn it off in Me.
- **Mobility and core**: a 10 minute warm-up, a 6 minute core finisher and a 5 minute cooldown you can add to any workout with one tap, plus a 25 minute mobility + core day that counts as an active day. Each move has a form guide. Optionally start every workout with the warm-up (Me tab).
- **Weekly goal**: pick your active days per week (1 to 7) in the profile. It applies right away.
- **Timer**: every timed set (planks, stretches, carries, cardio) has a play button. Get-ready countdown, seconds-to-goal, a beep at your goal, a Pause button, an automatic switch-sides cue for "each side" holds, and the screen stays awake. Done saves the time and ticks the set.
- **Journal** notes by day, plus a note on every workout.
- **Progress** charts: body weight against your goal, strength per exercise, active days per week.
- **Heart rate and effort**: log minutes, average and peak heart rate on any workout, or import them from Apple Health (Me tab). You get a zone gauge and plain-language feedback on whether the effort was too low, typical or too high for the kind of workout, plus progress charts.
- **Coach**: tips from your own numbers (pace, ready to add weight, stuck lifts) and answers to common questions. Works offline.

## Publish on GitHub Pages

1. Create a new repository on GitHub and upload everything in this folder to the top level of the repo.
2. In the repo, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
3. After a minute the app is live at `https://<your-username>.github.io/<repo-name>/`.

All file paths are relative, so it works under any repo name.

## Install on a phone

- **iPhone (Safari):** open the page, tap Share, then **Add to Home Screen**.
- **Android (Chrome):** open the page, tap the menu, then **Install app**.

Using the installed version also protects your data better, because browsers clear storage for sites you haven't opened in a while.

## Heart rate import

Me tab, Watch and heart rate. On an iPhone: Health app, tap your picture, Export All Health Data, then choose the export.zip here. It is read on your device and never uploaded. A CSV with columns like Date, Type, Duration, Avg Heart Rate, Max Heart Rate also works. Zones use your max heart rate (set it in Me, or it is estimated as 208 minus 0.7 times age).

## Your data

Everything is stored in your browser's local storage on that one device. Nothing is sent anywhere, and nothing about you is in this repo. Because of that:

- Use **Me → Download backup** about once a month and keep the file somewhere safe (iCloud Drive, Google Drive, email it to yourself).
- Use **Me → Restore from backup** to move to a new phone or recover after a reset.
- A repo that is public only exposes the app's code, not your log. Even so, don't put personal numbers in the source files.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest`, `icon*.png`, `icon.svg`, `apple-touch-icon.png` | Home screen install |
| `sw.js` | Offline support. Network first, so updates appear when you're online |

To update the app later, replace `index.html` in the repo. To force devices to refresh the offline cache, change `V` in `sw.js`.

## Exercise diagrams
Each free-weight, bodyweight and mobility exercise has simple stick-figure drawings (start and end positions) at the top of its guide sheet. They are drawn in code, work offline, and follow the written steps. They are sketches, not a substitute for the steps or a coach.

## Animation and color themes
Exercise diagrams now loop as a short animation at the top of the guide sheet (tap Pause to hold a pose; it stays still if your phone is set to reduce motion). Plank, side plank, deep squat hold, doorway stretch, arm circles and 90/90 show static start and end poses only.
Me tab > Color theme switches between Classic and Mermaid. Warm-ups always sit first and cooldowns last, even if you add exercises later.

Themes: Classic, Mermaid and Miami Vice (Me tab). Each has its own palette, iridescent button blend, app icon (icon-*.svg and icon-*-touch.png) and greetings. Mermaid has a 1 in 30 chance of a water pun; Miami Vice uses 80s greetings.

## Profile photo and sharing
Me > Profile has an optional photo (cropped to a small square and kept on this device). On the Log tab, Share this workout makes a link (the workout is packed into the link, nothing is uploaded) or a picture card. A friend who opens the link sees the workout and can do it or save it under Me > Shared with me. Their weights are not copied.

## Skills (calisthenics ladders)
The Skills tab has five step-by-step ladders: Push, Pull, Legs, Core and Mobility. You pick your current step. When you hit the target (for example 3 x 12 reps or 3 x 45 sec) in your last two workouts, the app suggests moving up. 19 new exercises with guides; most have animated diagrams. Cossack squat has no diagram yet.

## Day H: Home workout
A fourth plan day for home: jump rope intervals, two 5 lb dumbbells, a bench and bodyweight. Legs, push, core and mobility pieces follow your current Skills step. It is not part of the A/B/C rotation.

## Keyboard and timer (v19)
- Typing no longer makes the screen jump: renders keep your scroll position, inputs are at least 16 px (no iPhone zoom), the tab bar and timer bar hide while the keyboard is up, and the edited field is gently kept in view.
- The timer bar has an iridescent border, a big iridescent "Done · save set" button, and the play buttons and "Start timer" links are iridescent so they're easy to find.

## Motion polish (v20)
- Diagram animations ease out with a small settle, hold each pose 1.3 s, show a faint ghost of the starting pose, a cycle progress line, and a Slow (half speed) button next to Pause.
- Timer bar slides in, its progress line glides, and it pulses when you reach your goal time.
- Pop-ups fade and slide up; a set's check button pops when you tick it.
- All of this is off when your phone's Reduce Motion setting is on.

## Steadier data entry (v21)
- The layout locks the moment you tap a weight or reps box, so nothing resizes while the keyboard opens.
- Tapping a set's check no longer redraws the screen or closes the keyboard; the page refreshes after you finish typing.
- The Return/Next key jumps to the next box, and tapping a box selects its number so you can just type over it.
- Add set while typing puts the cursor in the new row.

## Suggested sessions (v22)
- After 3 logged workouts in the last 6 weeks, the Log tab shows up to three one-tap "Suggested for today" sessions built on your phone from your own data: a focus day for the body areas you've trained least, your favorites, and a level-up day for lifts where you hit top reps twice in a row. Resting joints are skipped.
- Sessions you start from a suggestion are remembered. Do the same one 3 times in 8 weeks and the app offers to add it to your rotation as Day D, E, F... Add it and it joins "Up next" after A, B, C.
- A day you added that hasn't come up in 8 weeks is offered for removal ("Remove" or "Keep it", and it won't ask again for 4 weeks).
- The add-exercise and swap pop-ups now keep a fixed height so they don't jump as the list filters.

## Your own pace (v23)
- Ticking a set now records the time. After 3 workouts with ticked sets (or imported watch durations), suggested-session lengths use your median minutes per set. Until then they use an estimate of 2.4 min per set plus 1 min per exercise.

## Workout categories (v24)
- The Log tab now sorts starting a workout into categories: Smart (learning suggestions), My days (A, B, C, H and days you added), At home (Home workout, Calisthenics, Warm-up flow, Stretch and recover, Mobility + core), Basics (Push, Pull, Upper, Lower), Try new (a sampler of exercises you've never logged, a skills starter, mobility you skip), and Free weights (full body, upper, lower, kettlebell day).
- Your last category is remembered. Walk/cardio and Empty workout are always at the bottom.

## Apex theme (v25)
- The app now has a single theme, Apex: ink-black ground (or cool lavender-white in light mode), a hot ember accent, and a fire-to-water iridescent sweep on buttons and the top edge. The theme picker, Classic, Mermaid and Miami Vice are gone.
- New greetings about building a dream physique, a time-of-day eyebrow ("Rise and train", "Midday power"), a finish message after each workout, and a new lightning-and-barbell app icon. Re-add the app to your home screen to pick up the new icon.

## Water and steel (v26)
- Apex now leans water and steel: deep navy ground, cool steel surfaces, electric azure accent, and an iridescent sweep of aqua, sky and silver.
- Graphics: an animated welcome banner (a steel barbell and lightning bolt over rolling waves with rippling rings), a wave underline under every page heading, a faint steel hatch and glow behind the app, ripple rings on "ready to move up" cards, and a new water-and-steel app icon. Motion turns off with Reduce Motion.

## Beginner calisthenics (v27)
- Two new days in My days and At home: Day N, Beginner calisthenics 1 (squat, incline push-up, glute bridge, reverse lunge, bird dog, calf raise, plank) and Day P, Beginner calisthenics 2 (superman hold, bench dip, wall sit, knee push-up, glute bridge, dead bug, side plank). About 35 minutes each.
- Five new exercises, each with step-by-step directions, "watch for" tips and an animated sketch: reverse lunge, wall sit, standing calf raise (bodyweight), superman hold, bench dip.

## Progression (v28)
- No fixed calendar. Inside any workout, an exercise shows "Ready to move up" when you hit the top of its rep or seconds range on every set in your last two workouts. If there is a harder version (wall → incline → knee → full push-up, squat → reverse lunge → Bulgarian split squat, glute bridge → hip thrust, bird dog → dead bug → hollow hold) one tap switches to it. Otherwise it asks for 2 more reps or 5 more seconds.
- This works the same on the beginner days, Home workout and any other day. The Skills tab still tracks the longer ladders.

## Move-up suggestions for weights and days (v29)
- Weights: reach the top of the rep range on every set in two workouts in a row (or go far above it in one) and the exercise suggests a 2 to 10% heavier weight, rounded to 2.5 lb (smaller for small muscles). If the smallest jump would be more than 10%, it suggests adding reps or slowing the lowering first.
- Bodyweight with very high reps (20+) and no harder version: suggests slower lowering, pauses or one-sided versions instead of more reps.
- A day is flagged "getting easy" when most exercises hit the top of the range in your last two workouts of it, with a one-tap start for the next day (A to B to C, Beginner 1 to Beginner 2 to Home workout).
- Sources are listed in Me > How move-up suggestions work: ACSM position stand on progression models (2009) and Schoenfeld et al. (2021).

## Plateau check and combinable sessions (v30)
- Plateau check: if an exercise has no new best in its last 3 workouts (best = estimated strength for weights, total reps for bodyweight, longest hold for timed), it shows "Progress has stalled here" with recovery tips and a one-tap "Do one fewer set today". Sources: Bell et al. 2023 (deloading) and the ACSM position stand.
- Add to any session: every workout, including a finished one and a warm-up flow, now has "+ Add a workout", "+ Warm-up", "+ Core finisher" and "+ Cooldown". Adding reopens the session. Add a workout opens the full category picker; the new exercises are merged in with warm-ups first and cooldowns last, and the title becomes e.g. "Warm-up flow + Lower body".

## Two more machines (v31)
- Triceps extension (machine) and Lateral raise (machine) are in the Push list with directions and watch-outs.

## Four more machines (v32)
- Hip abductor, hip adductor and chest fly machines added with directions. Seated leg curl was already in Legs.

## Cable and machine adds (v33)
- Seated row, biceps curl, seated calf raise machines; cable biceps curl, fly, lateral raise, overhead triceps, pull-through, glute kickback, crunch.

## Cable and machine twins (v34)
- Swap sheet lists the same move on other equipment first. Suggested sessions rotate in cable versions weekly.

## Weighted versions and warm-up harder swaps (v35)
- Weighted glute bridge and weighted dead bug added. Warm-up and stretch moves never show a stalled message. After 3 complete sessions they offer a harder version to swap in (hollow hold, weighted dead bug, weighted bridge, half split and more).

## Stability and sketches fix (v36)
- Cards above your sets no longer vanish when you tick a set; the page stays put when it redraws or the keyboard closes; lists keep their place after How to.
- Moving sketches for machine, cable and cardio exercises. Holds say they are holds.

## 3D how-to models (v37)
- Shaded mannequin with solid equipment; drag the picture to turn it. Seated machine moves now move in depth.

## Thoracic rotation replaced (v38)
- Prone Y raise takes its place in warm-ups, plans and swaps. Old logs keep the old name.

## Neon coast theme and split (v39)
- Sunset/lagoon colors with original art. The split banner on the opening screen switches between Sunset and Midnight.

## Female lead (v40)
- One woman leads the banner; tap it to flip Sunset/Midnight. The how-to model is a woman with a ponytail.

## Neon Split (v41)
Beginner full-body template (squat, press, pull, hinge, swing), 3 days a week. Assisted pull-up progress now counts less assistance as stronger.

## Beach banner (v42)
Sunset / midnight beach with a dumbbell in the sand. No people.

## Photo banner (v43)
banner.jpg (made in Canva) is the landing banner. Upload it along with the other files.

## One neon theme (v44)
Dark only, with colors from the banner. Pun greetings and finish messages; Big Dog shows about 1 in 55 opens.

## Back extension and Roman chair (v45)
Back extension machine plus Roman chair back extension, glute extension, weighted extension, hold and side bend.
