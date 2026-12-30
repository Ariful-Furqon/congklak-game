# Congklak

A playable version of Congklak (dakon), a traditional mancala game from Indonesia, in Indonesian and English.

**Play it: https://ariful-furqon.github.io/congklak-game/**

![The Congklak board](screenshot.png)

## Features

- Play against the computer at four levels, with a friend on one screen, or watch the computer play itself
- Turn-by-turn or simultaneous (traditional) opening
- Relay sowing from any hole, or on your own side only
- Hints, undo, move previews, and adjustable animation speed
- Upright board on phones, light and dark theme

## How it works

Everything is in `index.html`: plain HTML, CSS, and JavaScript, with no libraries and no build step. The computer player uses alpha-beta search with iterative deepening, up to ten moves ahead at the highest level.

To run it locally, open `index.html` in a browser.

## License

[MIT](LICENSE)
