# Architecture, VISUALIZER.2D-Graphs

| Piece | Where |
| --- | --- |
| The window | `PODS/POD.THIN/OS/Scanalyzer 2D/display.json`, id `Scanalyzer_2D` |
| What it opens | `SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/stats` |
| The host tab | `SCANALYZER.Like.audio/Web_Front/src/components/StatsTab/StatsTab.tsx:55` |
| The viewer | VISUALIZER.Like.audio `dist/2d.html`, found by `Web_Front/src/vizBase.ts` |
| This folder's tile | generated from the display's `"launcher"` by `launcher_mirrors()` in `WEB.OsApi/SRC/osapi/apps.py` |
| Snapshot | `PODS/POD.THIN/OS/system/project-apps.json`, written by `WEB.OsApi/SRC/build_os_manifests.py` |

```
Launch Pad tile (this folder) -> route -> OS window -> SCANALYZER tab StatsTab
        -> frame 2d.html <- records over viz.like.audio/host@1
```

`vizBase.ts` tries the relative path to the viewers, then the published copy on apk.audio.
