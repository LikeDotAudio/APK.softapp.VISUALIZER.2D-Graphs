# 📊 2D Graphs (`VISUALIZER.2D-Graphs`)

> **Type**: Softapp launcher place — this README and its wiki, no manifest and no code.
> **The window**: OS display `Scanalyzer_2D` — [`PODS/POD.THIN/OS/Scanalyzer 2D/display.json`](../../../OS/Scanalyzer%202D/display.json)

The Launch Pad shows a **2D Graphs** tile in this folder. The tile is **generated from the OS display**, not described here: `PODS/POD.THIN/OS/Scanalyzer 2D/display.json` says `"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.2D-Graphs"`, and the walker (`launcher_mirrors()` / `walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py`) takes that display's name, icon, description, group and stage as this folder's manifest, with `"route": "#/scanalyzer-2d"`. Opening the tile opens the OS window (`OS/Window Manager/launch-app`), which frames the page `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/stats`.

Until 2026-10-30 this folder carried its own `display.json`, a copy of the OS display with the same id and topic; the two drifted, so the copy went (LOOSE-softapps-12-softapp-folders). It and the README that described it are at commit `cd65efb`.

## Change it

Edit `PODS/POD.THIN/OS/Scanalyzer 2D/display.json` — the one source — then regenerate the Launch Pad snapshot (`python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py`). Moving this folder means changing that display's `launcher`.

**Remote repository**: `https://github.com/LikeDotAudio/APK.softapp.VISUALIZER.2D-Graphs.git` — a submodule of the monorepo.

**Documentation:** [Manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) · [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md) · [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md) · [Ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 2/2 since 2026-11-12 00:15 EST — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).
