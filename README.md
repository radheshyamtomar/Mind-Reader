# Mind Reader

A Rock-Paper-Scissors game in the browser that learns how you play and shows its reasoning every round.


## What it does
- The computer counts what you play, guesses your next move, then plays the move that beats it.
- After every round it explains the guess, for example: After rock you played paper 6 out of 9 times.
- A win-rate bar shows the computer's score, with a line at 33.3% (pure luck).
- Learning mode and random mode can be compared. Rules: A (most common move), B (what you play after your last move), C (win-stay, lose-shift).
- Experiment mode runs 30 learning rounds and 30 random rounds per player, hides the mode from the player, and exports a CSV.

## It does not cheat
The computer locks its move before you can click and shows a SHA-256 fingerprint of it. After the click, the move and salt are revealed and the fingerprint is rechecked. The CSV has committed_at and clicked_at for every round.

## Run it
Open index.html in a browser, or visit the live link. No installs, no libraries.

## Files
- index.html: the full game (final version)
- stage3-prototype/index.html: Stage 3 working prototype (runs side by side with the full version)
- docs/: report and screenshots
- data/: experiment CSV files

Author: Radheshyam Bharat Tomar
