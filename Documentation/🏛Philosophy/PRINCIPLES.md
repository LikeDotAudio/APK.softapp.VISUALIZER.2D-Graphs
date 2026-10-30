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

- **A pointer, not a window.** The manifest carries `route` `#/scanalyzer-2d` (PLAN-3415.01) and no page, so the Launch Pad lists the folder and `OS.launchApp`
  (`PODS/POD.THIN/OS/Window Manager/launch-app/launch-app.js`) opens `PODS/POD.THIN/OS/Scanalyzer 2D/display.json`, the window that frames
  `?solo=1#/stats`. The folder only keeps the entry where people look for it.
- **`arraysIn`, `dataOut`, `dataChannels` are read by nothing.** They are descriptive;
  `apkos/scanalyzer/handoff` is a `postMessage`, not an MQTT topic.

