# Principles — VISUALIZER.2D-Graphs

1. **One source per window.** The OS display `PODS/POD.THIN/OS/Scanalyzer 2D/display.json` is the only description of `Scanalyzer_2D`; this folder holds no copy of it (LOOSE-softapps-12-softapp-folders). A copy with the same id and topic drifted from the original twice over (names, stages, descriptions), so it was removed rather than kept in step.
2. **The tile stays where people look.** The folder is kept, and the OS display names it with `"launcher"`, so the Softapps tree still has the tile — `launcher_mirrors()` in `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py`.
3. **A pointer points by route.** The generated tile carries `"route": "#/scanalyzer-2d"`, the address-bar spelling of the display id (`OS/core/route/route.js`, `OS.routeSlug`), and the Launch Pad opens that window rather than a page of its own (`OS/Window Manager/launch-app/launch-app.js`).
