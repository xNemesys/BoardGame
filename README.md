# BoardGame

Phone-friendly helpers for board game nights.

- [`avalon/`](avalon/): a spoken narrator for the night phase of Avalon. `index.html` is the page and `clips.wav` holds the recorded lines. Keep both files together.

To try it locally, run `python3 -m http.server` in this folder and open `http://localhost:8000/avalon/`. The page can't load its audio when opened straight from disk.
