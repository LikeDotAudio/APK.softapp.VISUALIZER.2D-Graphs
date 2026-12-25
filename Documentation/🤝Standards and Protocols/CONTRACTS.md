# VISUALIZER.2D-Graphs contracts

This repository has no code. The contracts below are kept elsewhere and name this folder.

## Launcher contract

`PODS/POD.THIN/OS/Scanalyzer 2D/display.json` says `"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.2D-Graphs"`. `launcher_mirrors()` and `walk_project()` (`PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:235`, `:270`) then take the display's name, icon, description, group and stage as this folder's manifest.

## Window

| Item | Value |
| --- | --- |
| Display id | `Scanalyzer_2D` |
| Topic | `APK.audio/Gui/Display/Scanalyzer_2D` |
| Route | `#/scanalyzer-2d` |
| Group | Data Process / 2 · Views, stage 10 |
| App | `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/stats` |

## Viewer contract

The window frames VISUALIZER.Like.audio `2d.html` over `viz.like.audio/host@1` (`SCANALYZER.Like.audio/Web_Front/src/components/StatsTab/StatsTab.tsx:55`). See that repository's CONTRACTS.

The default view is `x: 'Pitch'`, `y: 'Brightness (centroid)'`, `color: 'UCS shade'`, kept in the browser under the prefix `scanalyzer_2d_v1_` (`StatsTab.tsx:30`-`35`).
