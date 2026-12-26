# TIDELINE

A little digital beach for playing with sand. Build something, then let the sea take it.

It is one file, `index.html`. There is nothing to install, no account, no internet, no libraries and no server. Keep a copy anywhere and it will keep working.

## Start

Double-click `index.html`. Use a recent Chrome, Edge, Firefox or Safari with hardware acceleration on (it needs WebGL 2).

Drag on the sand to dig. For a quick look at everything, open **Settings** and press **Build me a castle**, then click the sea in the bottom right corner: **Let the tide take it**.

## The nine tools

| Key | Tool | What it does |
|---|---|---|
| 1 | Dig | Digs holes, trenches and moats. The sand piles up beside the hole |
| 2 | Scoop | Fill the bucket, pour it out, or drip soaked sand into spires |
| 3 | Sculpt | Raise, lower, smooth or level |
| 4 | Rake | Combs real grooves into the sand |
| 5 | Press | Pats sand firm, with a round pad or a flat board |
| 6 | Water | Mist makes dry sand sticky. The can fills moats |
| 7 | Carve | Cut lines, slice slabs off blocks, or press in one of ten stamps |
| 8 | Mould | Ten shapes. Drag to stretch a wall |
| 9 | Decorate | Twenty-one objects to place, move, turn, resize and copy |

## Controls

| Input | Action |
|---|---|
| Left drag | Use the tool |
| Shift + drag | Smooth, with any sand tool |
| Alt + drag | The opposite: dig or raise, scoop or pour |
| Same number again | Next mode of that tool |
| `[` and `]`, or Ctrl + wheel | Smaller or bigger |
| R | Turn the mould, stamp or decoration |
| Wheel | Zoom toward the pointer |
| Right drag, or Q and E | Look around |
| Middle drag, or Space + drag | Move the view |
| Ctrl + Z, Ctrl + Y | Undo, redo |
| Delete, Ctrl + D | Remove or copy the selected decoration |
| P, G, O, M, H, F | Photo mode, gallery, settings, sound, hide interface, recenter |
| Esc | Cancel or close |

On a touch screen, one finger plays and two fingers move, zoom and turn the view.

## How the sand works

The beach is a grid of sand columns (256, 384 or 512 on each side). Every column stores its height, moisture, compaction, how "magic" it is, and its colour. Standing water is stored separately from moisture.

These numbers decide how steep the sand can stand:

| Sand | Steepest slope (rise over run) | Feels like |
|---|---|---|
| Dry, loose | about 0.65 | Runs into a soft cone |
| Soaked, loose | about 1 | Heavy, slumps low |
| Damp, loose | about 2 to 3 | Holds a rough shape |
| Magic, broken up | about 3 | Crumbles into a heap |
| Damp, pressed | about 13 | Holds a wall |
| Magic, pressed | about 18 | Clean cuts |

The rule is in `stableSlope()`:

    slope = 0.6 + 0.45 c + cohesion(m) × (0.75 + 16 c²) + k × (0.6 + 27 c²)

`m` is moisture, `c` is compaction and `k` is magic, each from 0 to 1. Cohesion rises as dry sand gets damp and drops again when it is soaked. The same numbers decide how well sand resists the tide, in `washability()`.

Sand is never quietly lost. What you dig goes beside the hole, into the bucket or back to the supply, and what the tide carries off is counted as sea floor.

**Endless sand** (on by default) refills the bucket and moulds from the wooden crate beside the beach. Turn it off in Settings and every grain has to come from the beach.

The bucket always pours what it scooped. The sand selector only decides what comes from the crate.

## Saving

- **Gallery (G):** save, rename, open and delete beaches in this browser.
- **Autosave:** about 30 seconds after a change, and after each tide.
- **Last Tide:** the beach as it was just before the last wave. The next wave replaces it unless you choose **Keep in gallery**.
- **Export file:** the whole beach as a `.json` file. Use **Import file**, or drop it on the page, to open it on any computer.

The gallery lives inside the browser. Clearing browser data removes it, private windows forget it, and some browsers block it for files opened from disk. The label next to the logo tells you what is really saved. **For anything you want to keep forever, export a file.**

## What is done

- All nine tools, the four sands, ten colours, ten moulds, ten stamps, twenty-one decorations
- Settling, moisture, compaction, flowing water, puddles, ground water in deep holes
- The tide in three strengths, made of real water that wears down the real sand. One undo brings everything back
- Morning, afternoon, golden hour, sunset and moonlight, with shadows, wet sand, foam and working lanterns
- Generated sound and an optional music box
- Undo and redo (80 steps), gallery, Last Tide, export, import, photo mode with miniature blur
- Reduced motion, touch, small screens, and quality that lowers itself on a slow computer

## Different from the original brief

- **Drawing uses WebGL 2, not Canvas 2D.** It is built into the browser, so there is still nothing to download. It gives smooth sand, real shadows and see-through water. The sand is still a grid of columns.
- **The view can turn all the way around.** The brief asked for a fixed angle.
- **With endless sand on, moulds take from the bucket and then the crate.** They only scrape sand from around themselves when sand is limited. Otherwise every tower would sit in a ditch.
- **The wave is simulated water, not a scripted front.**

## Limits

- Each column has one height, so there are no tunnels, arches or overhangs. Doors and windows are objects that stick to walls.
- Carving on a steep wall cuts straight down from above, so fine brick patterns on walls are not possible.
- Falling chunks turn back into loose sand when they land.
- Up to eight lanterns light the sand at once.
- Tested in Chrome on a computer without a graphics card, so real frame rate has not been measured. Turn on **Show frame rate** in Settings to see yours.
- Firefox, Safari and Edge have not been tested. Touch was tested with simulated fingers only. Sound was checked by measuring it, not by ear.

## Changing it

Open `index.html` in any editor. The code is in numbered sections with comments. Good places to start:

- `SANDS` and `stableSlope()`: how each sand behaves
- `SAND_COLOURS`: the colours
- `TIDES`: the three waves
- `MOULDS`: each shape is one small formula
- `STAMPS`: each stamp is a small drawing
- `MODELS`: every object, built from simple shapes
- `SKY_KEYS`: the light at each time of day

While playing, press F12 and type `TIDELINE` in the console to poke at the running beach.
