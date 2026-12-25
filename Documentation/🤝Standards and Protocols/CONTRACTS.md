# VISUALIZER.2D-Graphs contracts

This repository has no code. The contracts below are kept elsewhere and name this folder.

## Launcher contract

`PODS/POD.THIN/OS/Scanalyzer 2D/display.json` says `"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.2D-Graphs"`. `launcher_mirrors()` and `walk_project()` (`PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:235`, `:270`) then take the display's name, icon, description, group, stage and the other mirrored fields (below) as this folder's manifest.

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

## Window messages (solo mode)

The app is framed with `?solo=1#/stats`: one screen, no tab strip (`SCANALYZER.Like.audio/Web_Front/src/soloWindow.ts:29`; tab ids in `App.tsx:42`). It posts `{apkos:'scanalyzer', action:'ready', tab}` and `{apkos:'scanalyzer', action:'open', tab, name}` to the parent (`soloWindow.ts:39`-`58`); the shell sends `{apkos:'scanalyzer', action:'pick', name}` back (`PODS/POD.THIN/OS/Scanalyzer/hand-off/scanalyzer-hand-off.js`). The shell posts with target `*` and its listener does not check the origin.

## Mirrored manifest fields

`launcher_mirrors()` copies `name`, `icon`, `description`, `group`, `subGroup`, `stage`, `role`, `feeds`, `requires` (`apps.py:231`) and builds `route` as `#/` plus the slug of the display id (`:235`). `kind`, `class`, `topic` and `app` are not copied. A folder's own `display.json` would take precedence.

## Audit coverage

Read: `README.md` and this page (the repository has no source, config or script file), and, outside it, `PODS/POD.THIN/OS/Scanalyzer 2D/display.json` with the code cited above (cited parts only). Not read: the other `Documentation/` pages and the screenshots.
