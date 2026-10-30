# VISUALIZER.2D-Graphs principles

VISUALIZER.2D-Graphs holds no code. It is a manifest (`display.json`) naming one screen of the Scanalyzer web app
— the Stats tab: a UCS category pie, a category/subcategory bar chart and two scatter plots over `.PEAK` features, scoped by the scope bar — and filing it under `Softapps/VISUALIZER/`. Ecosystem rules are in the monorepo's
`Documentation/🏛Philosophy/` (*Soft Apps*); this page names what this folder keeps.

## The rules it keeps

1. **One build, many windows.** The screen is written once, in
   `PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/components/StatsTab/StatsTab.tsx`; this folder points at it with a deep link
   (`?solo=1#/stats`), chosen by `tabFromHash()` (`Web_Front/src/App.tsx:40`) from `TAB_IDS`
   (`:38`). Nothing is copied.
2. **The shell owns navigation.** With `?solo=1` the app hides its own header and tab strip and asks
   the shell to open another screen by `postMessage({ apkos: 'scanalyzer', … })`
   (`Web_Front/src/soloWindow.ts:41`), answered by
   `PODS/POD.THIN/OS/Scanalyzer/hand-off/scanalyzer-hand-off.js`.
3. **A manifest, not a module.** This repository declares where the screen is; the code lives in
   exactly one place.
4. **Soft front, no hardware.** The screen reads analysis records and plays audio through the app's
   shared `<audio>` element; it writes to no device and no bus topic.

## Where it breaks them

- **The launcher opens a folder, not the screen.** Under `Softapps/` the catalogue reads `entry`
  and `tech`, not `app` (`APP_MANIFEST` note, `PODS/POD.THIN/WEB.OsApi/SRC/server.py:2765`); this
  manifest has no `entry`, so `walk_project()` (`:3842`) lists it as a `folder` app that opens the
  directory. `PODS/POD.THIN/OS/Scanalyzer 2D/display.json` (id `Scanalyzer_2D`) frames the same URL and is what puts a window on the desktop (`list_displays()`, `PODS/POD.THIN/WEB.OsApi/SRC/server.py:610`, walks the OS tree only).
- **`arraysIn`, `dataOut`, `dataChannels` are read by nothing.** They are descriptive;
  `apkos/scanalyzer/handoff` is a `postMessage`, not an MQTT topic.

