# WRC 2027 Totalisator

Prediction game for 8 friends. Live at **https://justvici.github.io/Totalisator/**

## How it works
- Open the page, pick your name, guess. No login.
- **Champion pick** is open until round 1 starts (25 pts if exact).
- **Only the next rally** can be guessed: top 5, Sunday winner, power stage winner. It locks at 00:00 Vilnius time on the rally's first day, then the next rally opens.
- Picks stay hidden until the lock.
- Scoring: exact position 5 · in top 5, wrong position 1 · Sunday winner 5 · power stage 5.

## Entering results (organiser)
Open **https://justvici.github.io/Totalisator/#admin** → Rounds tab → pick the round → enter results → Save.
The real champion goes in on the Champion tab (same `#admin` link).

## One-time Firebase setup
1. https://console.firebase.google.com → **Add project** (name e.g. `wrc-totalisator`, Analytics off).
2. **Build → Firestore Database → Create database** → pick location `eur3` (Europe) → start in **production mode**.
3. Firestore → **Rules** tab → replace everything with the contents of `firestore.rules` → **Publish**.
4. **Project settings** (gear icon) → **Your apps** → web icon `</>` → register app (no hosting) → copy the `firebaseConfig` values.
5. Paste them into `firebase-config.js` in this repo and commit.

## Files
- `index.html` – the page
- `data.json` – players, drivers, calendar, lock times, point values
- `firebase-config.js` – Firebase connection (public by design; access is limited by the rules)
- `firestore.rules` – database rules: guesses can't be saved after a rally locks
