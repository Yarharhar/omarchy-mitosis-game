# Mitosis

![A triangle capture, then two triangular cells](media/demo.gif)

The same clip as a video, which is the one to post: [media/demo.mp4](media/demo.mp4).

Enclose bouncing cells. A cell that touches your line before you close it costs a life. A lone capture splits in two and takes the shape of the loop that caught it. Trap several cores in one loop and they do not divide.

A game for [Game Vibes](https://omarchy.org). Open the page with `#demo=1` to watch that capture play itself.

## Install

```bash
omarchy games vibes install https://github.com/Yarharhar/omarchy-mitosis-game.git
```

That clones into `~/Games/vibes/mitosis` and opens it. Later copies update with `omarchy games vibes update`.

## Play

Click and drag a line. Release to turn it into a barrier. Close a loop around a cell to capture it.

| | |
|---|---|
| Click and drag | Draw |
| Release | Solidify the line |
| WASD / arrows | Move the stylus |
| Hold Space | Draw, release to solidify |
| Esc | Pause |
| Q | Back to Game Vibes |

## Files

`index.html` and `icon.svg` are the whole game. It loads `../three.min.js`, which Game Vibes keeps beside the games.
