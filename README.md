# xNemesys Board Game

Phone-friendly helpers for board game nights.

- `index.html`: the home page, with a link to each game.
- [`avalon/`](avalon/): suggested role setups for 5 to 10 players, and a spoken narrator for the night phase. `clips.wav` holds the recorded lines, so keep it next to `index.html`.

To try it locally, run `python3 -m http.server` in this folder and open `http://localhost:8000/`. The Avalon page can't load its audio when opened straight from disk.
