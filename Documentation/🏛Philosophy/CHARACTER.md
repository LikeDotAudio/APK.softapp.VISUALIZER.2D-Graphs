# VISUALIZER.2D-Graphs character

**What it cares about:** one description of each window. This folder is deliberately empty of code.

## Voice

The README says plainly what the folder is: "Softapp launcher place — this README and its wiki, no manifest and no code."

From the host code for this window: "a canvas scatter with no point limit" (`StatsTab.tsx`).

## Odd choices

- A repository that exists so that a tile has a home.
- The tile is generated from a display file in the operating system, not from this folder.

## Scars

This folder once had its own `display.json`, a copy of the operating system display. The two drifted, so the copy was removed (commit `cd65efb` holds it). Two recharts scatters, capped at 3000 points, and a UCS donut and bar chart were the first 2D tab. ROAD-3571 replaced them with the framed viewer. Category counts moved to the Analyzer in the Examiner window.
