# Muscle Jar

*(formerly Weekly Pile; the repository and web address keep the old name so installed copies and saved data carry on)*

A phone web app that always tells you the next best exercise for your muscle targets, then logs your sets.
It's served by GitHub Pages at https://alpha4-git.github.io/weekly-pile/ and runs offline once installed.

## Install on Android (Firefox)

1. Open the address above in Firefox.
2. Menu (⋮) → **Install** (or **Add to Home screen**).
3. Open it from the home-screen icon. It loads the plan and exercise library on first launch.

Your targets, exercise library and logged sets are stored in Firefox on the phone. Nothing you log is sent anywhere.
Use **Data → Export everything** now and then for a backup zip.

## Views

The app opens on **Workout**. Tap the logo (top left) for the menu, which switches to Log, Goals, Plan or Data. The row under the header holds
today's group blocks (Push · Pull & abs · Legs); on those views the row shows the view's name and a ‹ back to Workout. The Workout page is
laid out so the log buttons sit above the bottom bar without scrolling on screens about 660 px tall or more (CSS pixels; most phones
in a browser). Why the app picked the current block is shown at the top of the priorities list (tap the middle of the bottom bar).
The app logs the last exercise page viewed and when it switched to it; if the app loads (reopened, reloaded or updated) within
15 minutes of that, it opens on that page.

- **Workout**: today's blocks on top (Push · Pull & abs · Legs; see *Sessions*), then one page per muscle in the current block that
  still needs sets today, starting with the muscle that most needs a set. Each page shows the best exercise
  for that muscle (with its figure or photos and the logger), then every other exercise that gives that muscle a full set,
  in priority order. Arrows and swipes walk the top 10 muscles; the middle button lists them. The order re-sorts after every set,
  and the page you're on stays put. An exercise you pick or log for a muscle stays its choice for the rest of the day.
- **Header**: logo, title, and the counter. **Counter**: sets needed today, as DY / WK / MO. DY brings the last N days (Plan → DY window, 1–5 days, today
  included) up to N days' share of the weekly set target (the Plan estimate ÷ 7 × N), WK brings the last 7 days up to the target, MO brings the 30-day average up to it (tap it for a table of each window's sets done, goal and need).
  The bar under the header is the last 7 days against the weekly target.
- **Logger**: tap − / + to move the weight 5 lb; press and hold either one (about half a second, with a short buzz) to move it 2.5 lb
  (10 → hold + → 12.5). Two log buttons: **Log · to failure** for working sets, and **Log** for a warm-up,
  a set feeling out a new weight, or a set learning the form. Every set counts toward the set targets (DY / WK / MO counter, Goals, the
  ranking and the session shares); only sets to failure earn muscle in the jar. Sets not to failure show muted, marked "Not to failure",
  and are skipped when picking the next session's starting weight and weight hints.
- **Machine settings**: under each exercise's name, *+ Machine settings* (or the saved note) opens a short text box for seat,
  pad or pin positions (up to 80 characters; Enter or Save). Clearing it removes the note. Notes go into backups.
- **Rep range and starting weight**: every exercise uses 7–14 reps (timed holds keep their own seconds). The weight box starts at
  the heaviest weight you've ever logged for 8 or more reps on that exercise, its **8RM** (shown with the other PRs, and starred
  "8RM PR" in the log when you beat it), with that set's reps;
  with no such set yet, it starts at your last set to failure. It resets to that each new day and otherwise keeps what you set.
- **Rest timer**: logging a set starts the rest; two tones sound when it ends (Data → Rest timer: on/off, volume). By default the
  beep plays only while the app is open. *Also beep with the app in the background* (off by default) bakes the tones into a sound
  file that starts with the Log tap and plays as media, so they sound with the app minimized or the screen locked; Android treats it
  as music and pauses other music apps for the whole rest. Pausing it from the phone's media controls, or skipping the rest, cancels it.
- **Weight** (menu): log your scale weight at the top (Enter or Log). The chart shows the last 30 days: your entries as dots and a
  dashed goal line from the fixed start (Dec 1, 2026 at 210 lb) to the goal weight and date set under it (default 198 lb on Feb 23,
  2027: 1 lb a week for 12 weeks), flat after the goal date. The y-axis runs from 1 lb above the start to 1 lb below the goal,
  widening only if an entry in view falls outside. Tap a dot for its value; entries are listed below (tap one to change its weight or time, × deletes it), and they
  go into backups (body-weight.json).
- **Muscle jar** (under the counter): today's estimated muscle from sets to failure, in cm³, and the balls it earns.
  An orange dot means some sets aren't in the jar yet; tap it to tick sets off (one by one or all at once), today's and any earlier ones left over.
- **Log**: every set, editable, with each set's muscle estimate (✓ once it's in the jar). The editor's To failure checkbox switches a set between the two.
- **Goals**: *Priorities* (the muscles furthest below target), every muscle's sets per week and focused share, and rolling
  sets-per-week charts (7-day, 30-day, year) overall and per muscle.
- **Plan**: a card per muscle with its target (sets per month) and minimum *focused* share; tap a card to edit. Also the target
  scale and filters for the exercise pool.
- **Data**: get the latest plan and library, import, export, search the library, app updates.

## How exercises are ranked

Each logged set credits muscles: **1** for a full set of the main mover, **½** for a genuine synergist (presses → triceps, front delts; rows → biceps, rear delts).
For each muscle the app tracks, over the last 30 days:

- `avg`: credited sets per week (the same number as the Goals 30-day line)
- `focused`: full-credit sets per week
- effective volume `eff = min(avg, focused ÷ minimum focused share)`. Half sets only count while enough focused sets back them.
- fatigue: recent sets decaying with an 18-hour time constant; readiness `R = 1 − (fatigue ÷ 11)³`, so a muscle drops out after about
  11 fractional sets in a session, where extra sets stop adding detectable growth ([Remmert 2025](https://sportrxiv.org/index.php/server/preprint/view/537), preprint)

The value of one more set for a muscle is `(gain in eff) × (target − eff) ÷ target`, times `R`. Sets for a muscle at its target cost a little,
and sets for a tired muscle cost more. An exercise's score is the sum over its muscles.

Priorities are muscles, ranked by the value of one more full set. Each priority page shows the best-scoring exercise that gives that muscle a
full set (so compounds win while their other muscles also need work), then every other exercise that gives it a full set, best-scoring
first (any the engine scores near zero right now come last, by name).
Ties between exercises that do the same work go to your original 16, then common staples, then beginner-level and machine/cable options.

### Sessions: full body in group blocks

Every session works the whole body, one group at a time. Each muscle's share for the day is its weekly target ÷ sessions a week
(Plan → Sessions a week, default 5), counted as effective sets (half sets for helper muscles; the focus minimum applies). At 15 sets a
week and 5 sessions that's 3 sets per muscle per session.

| Group | Muscles |
|---|---|
| Push | chest, front delts, side delts, triceps |
| Pull & abs | back, rear delts, biceps, abs (traps, forearms, neck) |
| Legs | quads, glutes, adductors, hamstrings, calves (abductors, lower back) |

Muscles that work together share a group, so a press's front-delt and triceps work and a row's rear-delt and biceps work land in the
same block. The row under the header shows each group's sets done today against its planned sets (✓ when its share is done). The
current block is the group you picked (until its share is done; tap it again to hand the choice back), else the group of your latest
set today, else the group with the most open sets. Pages show only that block's muscles still short of today's share. When every
share is done, they show extra sets ranked by need.

Why: split and full-body routines grow muscle alike when weekly sets match ([Ramos-Campo 2024](https://pubmed.ncbi.nlm.nih.gov/38595233/)),
and returns per session diminish, flattening out at about 11 fractional sets per muscle per session
([Remmert 2025](https://sportrxiv.org/index.php/server/preprint/view/537), preprint). Spreading each muscle over every session keeps
per-session volume low (3 sets) for the same weekly total.

### Parts of a muscle

Five muscles are split into parts that need different exercises. Each part gets a share of the muscle's full sets, and the muscle's page
suggests the part furthest below its share over the 30-day window. It stays on the part you're in the middle of (a full set for that
muscle logged today in the last 6 hours), so each session keeps one exercise and the parts alternate between sessions. The page shows
the count for each part. Picking an alternative still overrides it for the day.

| Muscle | Parts (share) | Why |
|---|---|---|
| Chest | Mid & lower (50%) · Upper (50%) | Incline press grew the upper chest more than flat press (Chaves 2020) |
| Back | Lats (50%) · Mid-back (50%) | Vertical pulls and rows load the lats and the mid-back differently |
| Biceps | Biceps (50%) · Brachialis (50%) | Incline curls favoured the biceps; preacher curls the brachialis and brachioradialis (Kobayashi 2026) |
| Quads | Squat-type (⅔) · Leg extension (⅓) | Leg extensions grew the rectus femoris; squats didn't (J Sports Sci 2021) |
| Hamstrings | Knee curl (50%) · Hip hinge (50%) | The short head of biceps femoris only crosses the knee, so only knee curls train it |

Not split: triceps (overhead extensions grew every head more than pushdowns, Maeo) and calves (standing raises grew the calves far
more than seated, and the soleus barely grew with either, Kinoshita 2023). Exercises are matched to parts by their `variant` label.
The shares are a starting design choice, not measured optima.

The result: compounds come first while several of their muscles are behind. Once the big muscles are covered, the remaining gaps and
focus minimums belong to small muscles, so their isolation exercises rise to the top.

### Muscle jar estimate

The jar counts skeletal-muscle volume, as if clay were added to your body. Each set to failure saves its own estimate (`mv`, cm³)
when it's logged, so later setting changes never rewrite history.

- Rate: **100 cm³ a week** (Data → Muscle jar → Muscle gain). Resistance training added 1.11 kg of skeletal muscle over about
  10.5 weeks on average in healthy adult men averaging 23.5 years ([Benito 2020](https://www.mdpi.com/1660-4601/17/4/1285)):
  1110 g ÷ 10.5 ≈ 106 g a week, ÷ 1.06 g/cm³ ≈ 100 cm³. Skeletal muscle mass is whole wet muscle (about 75% water, with its glycogen),
  and 1.06 g/cm³ is the density of that whole tissue, so the result is the volume of muscle added. Fat-free mass (1.56 kg) is higher
  because it also counts bone, organs, blood and water outside the muscles, so it isn't used.
- Per set: the week's volume ÷ the plan's weekly set estimate (W), so a full week of the plan earns the rate and more sets don't earn
  more. Benito found more sets per workout went with smaller whole-body gains, so the jar gives no credit for extra volume.
- Balls: cm³ ÷ one ball's volume (π/6 × d³; default 19.8 mm = 0.78 in = 4.07 cm³; Data → Muscle jar → Ball diameter), shown to two
  decimals; round at the end of the day.
- The rate is a study average for mostly young men over about 10 weeks; gains slow with training age, so lower it over time. A change
  only affects sets logged afterwards. Sets to failure saved without an estimate (logged before 1.5, or imported from an older backup)
  get one when the app opens. 1.10 recomputed every earlier set once under this formula (they had used 147 g a week of fat-free mass,
  scaled by √(W ÷ 53)); jar ticks were kept.

## Files

```
index.html, app.js, app.css     the core app
sw.js                           offline cache; new versions wait for "Install update"; exercise photos cached once viewed
manifest.webmanifest, icons/    home-screen install
content/index.json              list of exercise files, the plan file and the library bundle (with versions)
content/plan.json               muscles, default monthly targets and focus minimums
content/exercises/<id>.json     the 17 hand-reviewed exercises with drawn figures (cues, credit, references, figure)
content/library.json            218 more exercises from the free-exercise-db, each reviewed by hand (photos from the database)
tools/build-content.js          builds the 17 drawn-figure exercises, plan.json and index.json
tools/reviewed/*.js             the reviews: cues, safety notes, muscle credit, emphasis, reps, rest and reference link per exercise
tools/import-fedb.js            builds content/library.json from the reviewed entries only
```

Rebuild: `node tools/import-fedb.js <free-exercise-db>/dist/exercises.json <commit sha>` then `node tools/build-content.js`
(raise `LIBRARY_VERSION` in build-content.js when library.json changes).

### Exercise file (`type: "exercise"`)
`id`, `version` (raise it to push a change), `name`, `short`, `equipment` (label), `equip` (filter key), `level`, `mechanic`, `reviewed`,
`unit`, `step`, `perSide`, `rest` (seconds), `lo`/`hi` (rep range), `credit` (muscle → 1 or 0.5), `cues`, `safety`, `refs` (https links),
`figure.svg` (reviewed exercises; drawn with the app's CSS classes, sanitized on import) or `images` (free-exercise-db photo paths, loaded from a fixed commit).

### Plan file (`type: "plan"`)
`id`, `version`, `name`, `muscles` (key → label), `targets` (key → sets per month), `focus` (key → minimum share of full sets, 0–1).
`items` is the old fixed list, kept so version 1.1 of the app still works until it updates.

### Export zip
`plan.json`, `plans/`, `exercises/`, `logs/` (one JSON file per set: `id, ex, w, unit, r, t`), and `settings.json`
(target scale, DY window, your targets and focus minimums, pool filters, hidden exercises). The same zip can be imported to restore everything.

## Exercise review
Only reviewed exercises are suggested. Every database exercise the app used to import was reviewed by hand (October 2026):
218 were kept and 282 were left out, each with its reason in [tools/reviewed/rejected.md](tools/reviewed/rejected.md).
For every exercise in the library (the 17 with drawn figures and the 218 from the database):
- both photos were looked at (dropped if wrong or unclear; reordered when the second photo shows the starting position);
- every cue, the safety note and the muscles were checked one by one against the linked reference page (October 2026).
  Anything the page contradicts was rewritten to match it. A few setup and safety details the page doesn't mention
  (safety arms, stoppers, "one set = both sides") were kept because they only make the exercise safer or match how the app counts.
  Where the photos show a different version from the reference, the exercise was replaced or dropped; where a photo only
  goes further than the reference (higher, deeper), the cues say so;
- a variant that only changes posture, support or guidance (seated, chest- or head-supported, Smith-machine rails,
  one arm or leg at a time) uses the main version's reference page, with a note saying so, when the working joints
  move the same way. A variant that changes how the load is held, or needs a clean, a jump or a partner, was left out;
- muscle credit is the app's volume-counting rule, not a copy of the page's "primary" list: 1 for the muscle the exercise
  directly trains, 0.5 for muscles it works indirectly (front delts and triceps on presses, biceps and rear delts on rows),
  the "fractional" counting used by Pelland et al. (2024). StrengthLog often lists those helpers as primary.

Left out: explosive and Olympic-style lifts, joint-unfriendly positions (behind-the-neck presses, bench dips), partner-assisted moves,
near-duplicates, band and chain setups on barbell lifts, anything that needs a kettlebell clean, the dumbbell kickback
(StrengthLog calls it a poor choice), exercises with no StrengthLog or ACE page, and versions whose photos don't match any reference
(two-cable overhead curl, seated two-arm cable lateral raise, standing-on-band lateral raise, low-back-support dumbbell press,
separate "triceps" and "chest" dips: StrengthLog describes one bar dip).

## Sources
- Exercise photos: [free-exercise-db](https://github.com/yuhonas/free-exercise-db) (Unlicense / public domain), loaded from a fixed commit.
- Technique and muscles worked: [StrengthLog exercise directory](https://www.strengthlog.com/exercise-directory/), one page per exercise;
  the drawn-figure exercises and a few exercises StrengthLog doesn't cover (reverse crunch, stability-ball and suspension-strap moves)
  use [ACE's exercise library](https://www.acefitness.org/resources/everyone/exercise-library/).
  The arm extension machine follows the setup and motion printed on the Cybex Eagle NX placard and the
  [manufacturer's page](https://www.lifefitness.com/en-us/cybex/eagle-nx-arm-extension).
- Set counting: Pelland et al., [The Resistance Training Dose-Response](https://sportrxiv.org/index.php/server/preprint/view/460) (SportRxiv preprint, 2024).
