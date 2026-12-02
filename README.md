# Copernican Solar Puzzle

A one-level browser puzzle built around a Copernican astrolabe. Six planets ride six rings around the Sun, and turning one ring tugs its neighbors. Line all six planets up in a single row with the Sun to win.

It is written for children, runs on almost any phone (including older ones), and needs no libraries, no build step and no external art. Everything is drawn with simple line art in SVG.

![Selecting Venus shows which rings move with it](docs/screenshot-play.png)

## Play

Live game: **https://vincentkovar.github.io/copernican-solar-puzzle/**

## How to play

1. **Pick a planet.** Tap the planet on the board or tap its name below the board.
2. **Read the tags.** Small tags appear on the rings and show who else moves when you turn the selected planet. `+` means clockwise and `-` means counter-clockwise. One step is one twelfth of a circle. Amber tags move the same way as the planet you turn, blue tags move the opposite way.
3. **Turn it.** Use the **Clockwise** and **Counter** buttons. Counter-clockwise flips every sign.
4. **Line them up.** Get all six planets onto one straight line out from the Sun. A faint dotted line shows planets that already line up, and the dots at the top count your best group.

One move can fix a planet and knock another out of place, so think a few moves ahead.

### Buttons

| Button | What it does |
| --- | --- |
| Undo | Takes back your last move |
| Hint (3) | Selects a planet and tells you a move that gets you closer. You get three per game |
| Restart | Puts the puzzle back at the start. Tap twice to confirm |
| Sound | Turns the move sounds and the success sound on or off |
| ? | Shows the instructions again |

Keyboard: `1` to `6` pick a planet, left and right arrows turn it, up and down arrows change planet, `U` undoes, `H` gives a hint.

### Scoring

The puzzle is solvable in 12 moves at best, and the game tells you that number up front.

| Stars | Moves |
| --- | --- |
| 3 | 18 or fewer |
| 2 | 30 or fewer |
| 1 | Any finish |

![The win screen](docs/screenshot-win.png)

## How the rules work

Each ring has its own coupling to its neighbors. The table shows what happens when the ring in the left column is turned one step clockwise.

| Turn | Mercury | Venus | Earth | Mars | Jupiter | Saturn |
| --- | :-: | :-: | :-: | :-: | :-: | :-: |
| Mercury | +1 | -1 | | | | |
| Venus | +1 | +1 | +2 | | | |
| Earth | | -1 | +1 | +1 | | |
| Mars | | | +2 | +1 | -1 | |
| Jupiter | | | | -1 | +1 | +1 |
| Saturn | | | | | +2 | +1 |

The starting position was chosen by searching every reachable board state (about 1.5 million of them) so that the shortest possible solution is exactly 12 moves. Moves can be done in any order, which is why hints and the move counter stay reliable.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: HTML, CSS and JavaScript in one file |
| `next.html` | Where the player goes after winning. This one is a placeholder, so replace it with your own page |
| `success.mp3` | Played on a win (see Credits). The game works silently if the file is missing |
| `docs/` | Screenshots used in this README |

## Run it locally

Open `index.html` in any browser. No server is needed.

## Test helpers

Add these to the end of the page address:

- `#test` stops the automatic jump to `next.html` after a win. The Continue button still works.
- `#almost` starts one move away from solved (turn Earth clockwise), which is handy for testing the win screen and the fade.

## Customizing

- **Next page:** the win screen fades to black and loads `next.html`. To fade in smoothly on the next page, include the short fade-in animation used in the placeholder `next.html`.
- **Different puzzle:** edit the `M` table (coupling rules), `START` (starting positions, 0 to 11 per ring) and `NEED0` and `PAR` (one best solution and its move count) near the top of the script in `index.html`.
- **Colors:** the amber theme comes from the CSS at the top of the file and the `COLORS` array in the script.

## Browser support

Written in plain ES5 with SVG, so it should work on iOS 9 and later, Android 5 and later, and any current desktop browser. The Alice font loads from Google Fonts and falls back to Georgia if it cannot load.

## Credits

Built with Claude. The idea of the Sun-centered system comes from Nicolaus Copernicus, who published it in 1543.

Success sound: "Level up success sound effect (game achievement, winning notification)" by Alexander, from [Orange Free Sounds](https://orangefreesounds.com/level-up-success-sound-effect-game-achievement-winning-notification/), licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). This license allows non-commercial use only, so replace the sound if you ever sell or monetize the game.
