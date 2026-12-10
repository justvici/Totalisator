# WRC 2027 Totalisator

Prediction game for 8 friends: Arvydas, Aras, Edvinas, Justas L, Justas V, Kajus, Nedas, Vilius.

**Play here:** https://claude.ai/artifact/RV9oNhytnrvyr9XpH22DEC (Claude account needed; ask Just for an Editor invite)

This repo holds the page's source. The page runs inside Claude and uses Claude's built-in shared database,
so opening it on GitHub Pages shows "Sign in to Claude" and can't save guesses.

## Rules
- Champion pick: open until round 1 starts, 25 pts if exact.
- Only the next rally can be guessed (top 5, Sunday winner, power stage winner). It locks at 00:00 Vilnius time on the rally's first day.
- Picks stay hidden until the lock.
- Exact position 5 · in top 5, wrong position 1 · Sunday winner 5 · power stage 5.
- Only the page owner can enter results.

## Files
- `index.html` – the page
- `data.json` – players, drivers, calendar, lock times, point values
