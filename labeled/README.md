# Labeled

A two-run browser game about **labeling theory** (Juvenile Delinquency, Fall 2026 final project).

Same kid. Same mistake. Two endings. The player walks one kid through the same town twice:

- **Run A, "Nobody saw":** the mistake goes unnoticed.
- **Run B, "Caught":** the mistake leads to a public label, and the town reacts differently.

Checkpoints follow the labeling diagram from class:
Primary deviance → Label → Opportunity structures / Subcultures / Self-concept → Secondary deviance.

## Run it
It's a single static `index.html` with no build step and no dependencies.
Open it in a browser, or serve the folder with any static host.

## Deploy to GitHub Pages
1. Copy this `labeled/` folder into your GitHub Pages repo.
2. Commit and push.
3. It will be live at `https://<your-username>.github.io/labeled/`
   (or `https://<your-username>.github.io/<repo>/labeled/` for a project site).

Fonts load from Google Fonts. If they can't load, the game falls back to system fonts.
Progress (which runs you've played) is saved in the player's own browser with localStorage.

## Credits
- Two-run design inspired by *Drive the Journey* (summer 2026 pitch game).
- Concepts: Lemert (primary/secondary deviance), Tannenbaum ("tagging"),
  Cooley (looking-glass self), differential association, and the labeling diagram from lecture.
