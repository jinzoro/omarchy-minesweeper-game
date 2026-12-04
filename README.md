<p align="center">
  <img src="icon.svg" width="112" height="112" alt="Minesweeper icon">
</p>

<h1 align="center">Minesweeper</h1>

<p align="center">Classic Minesweeper on a 3D tile board, made for <strong>Game Vibes</strong> on Omarchy.</p>

Clear every safe tile without opening a mine. The timer starts on your first reveal, so a faster clear is a better score. The board saves itself as you play, so closing the game or reloading the page never loses your place.

## Features

- Three boards: Easy, Medium and Hard, with a separate best time for each
- A first reveal that is always safe, and flood-fill opening for empty areas
- Chording: open a number's neighbours at once when its mines are flagged
- Keyboard and mouse play, with a movable cursor and glowing highlight
- 3D extruded tiles, bobbing flags, spinning mines, dust, reveal bursts and bloom
- Follows the desktop theme, including light themes, with synthesized sound
- Saves the board in progress and restores it on load
- Small, self-contained install: one HTML file, no build step, no downloaded assets

## Install

### Requirements

- Omarchy with **Game Vibes** (the Game Vibes games folder is `~/Games/vibes`)
- A WebGL-capable browser; Game Vibes supplies `three.js` for the game

### From the Omarchy menu

1. Press <kbd>Super</kbd> + <kbd>Space</kbd> to open the Omarchy menu.
2. Go to **Install → Gaming → Game Vibes**.
3. Paste this repository's URL:

   ```text
   https://github.com/jinzoro/omarchy-minesweeper-game
   ```

Game Vibes clones it to `~/Games/vibes/minesweeper` and opens it.

### From the command line

```bash
omarchy games vibes install https://github.com/jinzoro/omarchy-minesweeper-game
```

The repository name is `omarchy-minesweeper-game`, so the installer strips the `omarchy-` prefix and `-game` suffix and installs it as **`minesweeper`**.

### Manually

If you prefer not to use the installer:

```bash
git clone https://github.com/jinzoro/omarchy-minesweeper-game ~/Games/vibes/minesweeper
```

Make sure `~/Games/vibes/three.min.js` exists. Game Vibes creates it when it first opens; the game loads three.js from `../three.min.js`. Then open Game Vibes and choose **Minesweeper**.

### Updating

Games installed from a git repository can be updated in place:

```bash
omarchy games vibes update
```

### After a PC reset

Install the game again with the one-line command above. This repository is the backup of the game itself. Your best times and any saved board live in the browser's local storage, so they only survive a reset if you also back up the Game Vibes app data.

## Play

Open **Game Vibes** from the app launcher (<kbd>Super</kbd> + <kbd>Space</kbd>) and pick **Minesweeper**.

The timer starts on the first reveal. A round is won when every safe tile is open; opening a mine ends it. Flags are optional, but they protect tiles from accidental clicks and let you chord.

### Controls

| Input | Action |
| --- | --- |
| <kbd>←</kbd> <kbd>↑</kbd> <kbd>↓</kbd> <kbd>→</kbd> / <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Move the cursor (hold to repeat) |
| <kbd>Space</kbd> / <kbd>Enter</kbd> | Open the tile; on an open number, chord its neighbours |
| <kbd>F</kbd> / <kbd>Shift</kbd> | Plant or remove a flag |
| Left click | Open the tile |
| Right click | Flag the tile |
| <kbd>1</kbd> <kbd>2</kbd> <kbd>3</kbd> | Easy, Medium, Hard board |
| <kbd>R</kbd> | Start a new board |
| <kbd>Esc</kbd> / <kbd>P</kbd> | Pause or resume a round |
| <kbd>Q</kbd> | From pause, go back to Game Vibes |
| <kbd>Esc</kbd> | From the title or end screen, go back to Game Vibes |
| <kbd>M</kbd> | Sound on or off |
| <kbd>?</kbd> | Show the controls |

### Boards

| Board | Size | Mines | Best time saved as |
| --- | --- | --- | --- |
| Easy | 9 × 9 | 10 | `omarchy-game:minesweeper:best:easy` |
| Medium | 15 × 11 | 26 | `omarchy-game:minesweeper:best:medium` |
| Hard | 21 × 14 | 50 | `omarchy-game:minesweeper:best:hard` |

Only a won round can set a best time, and each board keeps its own.

### Saved progress

The current board is written to local storage after every move and once per second while the timer runs. Reopening the game restores the board, cursor, timer and flags. The saved board is cleared when a round is won or lost, and **R** starts a fresh board.

### Seeded rounds

Add `#seed=1` to the page address to replay the same board every time, which is useful for testing or comparing runs. Seeded rounds never read or write saved progress or best times.

## How it is made

- `index.html` — the whole game: markup, theme-aware styling and the three.js game in one file
- `icon.svg` — the 256×256 rounded tile icon shown in Game Vibes
- three.js is loaded from `../three.min.js`, which Game Vibes provides; there are no CDN requests, images or font files
- All geometry is built from three.js primitives, `ExtrudeGeometry` and canvas-drawn textures
- Sound is synthesized with the Web Audio API
- The interface takes its colours from the desktop theme passed in by Game Vibes, with dark and light palettes

There is no build step: edit `index.html`, reload the page, and play.

## License

This is a personal project. Add a license file if you want to grant others explicit rights to reuse it.
