# 2D Graphs manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

The 2D Graphs window shows two values of each scanned sound against each other. Each point is one sample.

This repository holds no program. It marks the place of the **2D Graphs** tile. The screen is part of SCANALYZER.

## Before you start

- The operating system shell must run.
- SCANALYZER must have a sample collection.

## Start the window

1. Open the operating system shell.
2. Open the Launch Pad.
3. Press the **2D Graphs** tile.

## The screen

![The screen that the 2D Graphs tile opens, with no data](../%F0%9F%93%B8Shots/2d-graphs-screen.png)

The picture shows the window with no samples and no host data. The bottom row is the Scanalyzer footer.

## Operate the window

1. Scan or load a sample collection in Scanalyzer.
2. Open the **2D Graphs** tile.
3. Select the X field and the Y field in the top bar.
4. Select a colour field and a size field, if you want them.
5. Click a point to hear or inspect that sample.

Preset 1 shows Pitch and Brightness. Preset 2 shows Attack and Sustain. These replace two older charts.

## Troubleshooting

| Problem | Cause | Action |
| --- | --- | --- |
| "The data sent has no records." | No samples are loaded or selected | Scan a folder, or widen the scope |
| The tile is missing | The Launch Pad snapshot is old | Run `python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py` |
| The window shows no viewer | The viewer files are not served | Check VISUALIZER.Like.audio `dist/` |

## Limits

- The window shows only the samples that SCANALYZER sends to it.
- To change the tile, edit the display file of the operating system, not this repository.
