# Coach: getting it on your phone

The app is 3 files (`index.html`, `manifest.json`, `icon.svg`). It needs to live at a web address so that Strava can send you back to it after you log in. GitHub Pages is free and simple.

## 1. Put it online (GitHub Pages, ~5 min)

1. Make a free account at github.com (skip if you have one).
2. Create a new **public** repository, e.g. `coach`.
3. Click **Add file → Upload files**, drag in `index.html`, `manifest.json`, `icon.svg`, and commit.
4. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
5. After a minute your app is live at `https://YOUR-USERNAME.github.io/coach/`.

## 2. Create a Strava API app (~2 min)

1. Go to https://www.strava.com/settings/api
2. Fill in any name, category, and website.
3. **Authorization Callback Domain:** `YOUR-USERNAME.github.io` (the domain only: no `https://`, no `/coach`).
4. Save. You'll see a **Client ID** and **Client Secret**.

## 3. Connect on your phone

1. Open `https://YOUR-USERNAME.github.io/coach/` on your phone.
2. Paste in the Client ID and Client Secret, then tap **Connect with Strava** and allow access.
3. Add it to your home screen:
   - **iPhone (Safari):** Share → Add to Home Screen
   - **Android (Chrome):** ⋮ menu → Add to Home screen / Install app
4. Open ⚙ to set your goal, max heart rate, and training days per week.

Your keys and data are stored only in your phone's browser. Nothing goes to any server except Strava.

## How the coach decides

- **Fitness:** your 6-week average training load. **Fatigue:** your 1-week average. **Form** = fitness minus fatigue.
- **Load ramp:** this week's load compared with your 4-week average. Above 1.3 is risky, above 1.5 means a rest day.
- Load is calculated from heart rate (TRIMP). Without HR it uses Strava's Relative Effort, or else a guess based on duration.
- The rules: no two hard days in a row, rest after 6 days in a row, ease back in after 4+ days off, a long session at the weekend, a hard session when you're fresh, and about 80% of your training easy.

## Testing on your computer

Run `python -m http.server 5173` in this folder and open http://localhost:5173. For Strava login, set the callback domain to `localhost`.
