# Congklak

A playable version of Congklak (dakon), a traditional mancala game from Indonesia, in Indonesian and English.

**Play it: https://ariful-furqon.github.io/congklak-game/**

![The Congklak board](screenshot.png)

## Features

- Play against the computer at four levels, with a friend on one screen, or watch the computer play itself
- Take turns from the start, or start together as in traditional play
- Relay sowing from any hole, or on your own side only
- Hints, undo, and move previews that get scarcer at higher levels
- Animated step-by-step guide to the rules
- Main menu for the mode, level, and rules; a paused game can be continued, even after a reload
- Animated sowing, win and lose scenes, and full-screen mode
- Phone layout that fits the whole game on one screen, light and dark theme

## How it works

Everything is in `index.html`: plain HTML, CSS, and JavaScript, with no libraries and no build step. The computer player uses alpha-beta search with iterative deepening, up to ten moves ahead at the highest level.

To run it locally, open `index.html` in a browser.

## License

[PolyForm Noncommercial 1.0.0](LICENSE). You may use, change, and share this game for any noncommercial purpose, including teaching and research. For commercial use, please ask for permission first.
