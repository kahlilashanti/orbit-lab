# Orbit lab

A one-page study app for a physics test on uniform circular motion, Kepler's laws, and gravitation.
Everything lives in `index.html`: Bootstrap 5.3 from a CDN plus vanilla JavaScript. There's no build step, and progress saves in the browser's localStorage.

## What's inside

- **9 skills, each with a mastery bar:** direction of force, centripetal acceleration, period/frequency/rpm, hill vs valley, friction on a flat curve, vertical circle, ratio reasoning, Kepler's third law, gravitation.
- **Randomized problems:** every answer is computed in code from the generated numbers. Circular motion uses clean numbers (g = 10, π² ≈ 10), so no calculator is needed. Gravitation shows the constants on screen and allows a calculator.
- **Coach mode** (off by default): up to 3 hints per problem (concept, formula, worked solution). Each hint lowers the XP for that problem.
- **Mistake detection:** after a wrong answer, one sentence names the likely mistake (diameter vs radius, forgot to square v, sign mix-up, km/h, wrong exponent, and so on).
- **Retries:** missed problem types come back a few problems later with new numbers. Weak skills show up more often.
- **Game layer:** XP, levels, streaks, achievements, and confetti on level up and mastery. A skill is mastered after 5 correct in a row using at most 1 hint each.
- **7-day plan** with a daily quest, a 20-question timed practice test (days 6 and 7), and formula cards with a "which formula do I use?" decision tree.
- **Missed problems screen:** every wrong answer (from practice or the test) is saved with the prompt, the answer given, the correct answer, the likely mistake, and the skill. It keeps the latest 100, newest first, and you can filter by skill. **Practice these again** replays each one with fresh numbers, and **Print** gives a clean black-on-white page.
- **Menu:** export or import progress as JSON (includes the missed list), or reset everything.

## Run it locally

Option 1: double-click `index.html` to open it in a browser. That's all you need.

Option 2: serve the folder, which is closer to how GitHub Pages behaves:

```sh
cd zion_physics
python3 -m http.server 8000
```

Then open http://localhost:8000.

You need an internet connection the first time so Bootstrap can load from the CDN.

### Self-test

Every page load runs a self-test that generates 200 problems from each generator. It checks that:

- answers are finite
- clean-number problems give tidy values
- the correct unit is in the dropdown
- the app's own answer grades as correct
- the sig fig check is enforced where the problem asks for it
- no dashes appear in the copy

To see the result, open the browser console (Cmd+Option+J in Chrome). You should see:

```
Self-test passed: 6600 problems from 33 generators across 9 skills
```

The result is also stored in `window.__selfTest`.

## Deploy to GitHub Pages

1. Create a new repository on GitHub, for example `orbit-lab`. It must be public on a free account.
2. Push this folder to it:
   ```sh
   cd zion_physics
   git init
   git add index.html README.md
   git commit -m "Orbit lab study app"
   git branch -M main
   git remote add origin https://github.com/<your-username>/orbit-lab.git
   git push -u origin main
   ```
3. On GitHub, open the repo and go to **Settings > Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, the branch to **main**, and the folder to **/ (root)**. Click **Save**.
5. Wait a minute or two, then refresh the Pages settings screen. Your site's URL appears there, usually `https://<your-username>.github.io/orbit-lab/`.

Notes:
- Progress is saved per browser and per site. Progress from `file://` or `localhost` won't carry over to the GitHub Pages URL. To move it, use **Menu > Export progress** in one place and **Import progress** in the other.
- To update the site, commit and push again. Pages redeploys automatically.
