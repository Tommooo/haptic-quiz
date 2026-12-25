# Haptic Quiz

A fast, mobile-first quiz with haptic feedback, tactile sounds and three 8-question categories.

Live: https://tommooo.github.io/haptic-quiz/

Single file, no build step. GitHub Pages serves `index.html` from `main` at the repo root.

## Haptics

- iPhone (iOS 17.4+ Safari): a visually hidden native `<input type="checkbox" switch>` is toggled through its label inside each tap, which fires the Taptic Engine.
- Android (Chrome): `navigator.vibrate()` patterns for tap, correct, wrong and win.
- Synthesised Web Audio clicks and chimes back up the feel on every device. Sound and Haptics can each be toggled in the header.
