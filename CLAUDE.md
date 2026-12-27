# Randomizer: notes for Claude

Glen Drutz ("Mr. Drutz") is a grade 8 teacher. He presents from a laptop trackpad (no pen or stylus). He wants plain-language answers and results checked on the live site.

## The site
- Live: https://gdrutz-blip.github.io/random/ (GitHub Pages, repo `gdrutz-blip/random`). Pushing to `main` publishes it.
- The whole app is one file, `index.html` (HTML, CSS, JS). Edit it directly. `tools.json` holds the shared "More teacher tools" list.
- Data is saved in the browser only, under `groupmaker.v1`. No class lists are built in and no student names are stored in the repo.

## What it has (so you don't rebuild it)
- Groups by size or number, group names, set groups, roles, marker/calculator holders. A set group with a Size keeps exactly its own students (no top-up, no keep-together partner pulled in); a blank Size fills it to match the other groups, and a note under it says so.
- Rules: keep apart, keep together, with one of, never a pair. Contradictions are flagged, not fatal.
- Boy/girl balance (More group options, per class): no group gets exactly one boy or one girl. Students are marked by tapping chips in "Mark boys and girls" mode (stored as `gen: 'b'|'g'` on the student). Other rules win over balance; shortfalls show in teacher view only, never on the projector.
- Keep apart can also keep one student away from several others (a rule with `who`); they can still be with each other.
- Names in rules and set groups are added with a type-ahead box (Enter adds the best match; commas or a paste add several; Enter on an empty rule box adds the rule).
- Students: absences clear each day, multiple and combined classes, backup as a file (Download / Open) or as text (Copy / Restore). Open tabs stay in sync through the `storage` event.
- Class view (projector): six shuffle animations plus Surprise me and None, Quick/Normal speed, ⚙ Options (Edit groups, Clear groups, animation, speed, sound), timer, Pick a student (one window with Student, Group and Wheel; one shared list of who has had a turn, `c.turns`, that lasts across days until Start over; Make an order lists the whole class in random order; space bar picks/spins again), quotes, six themes. Class view keeps the screen awake (Wake Lock); Escape closes one panel at a time, then Class view.

## Preferences
- Fewer on-screen items by default; extras should be quiet and easy to ignore.
- Neutral wording ("More teacher tools"), nothing self-promotional.

## Sister sites
Seating Planner, Math Strings and this site link to each other. Only this site reads `tools.json`; the others have fixed lists in their own files (see README). G8MES and Drama Scene Builder are student activities and are deliberately not linked. Gym Team Maker is held back until Glen says it is ready.

## Working here
- Pull before editing and before pushing; other sessions also edit this repo. If a push is rejected, `git pull --rebase`, then push.
- Commit identity (a privacy check blocks Glen's real email): `git -c user.name="gdrutz-blip" -c user.email="gdrutz-blip@users.noreply.github.com" commit ...`
- Test with Playwright (`require('playwright')`) against `file:///.../index.html`, then confirm on the live site after publishing.
- Publish to `main` only when Glen says to.
