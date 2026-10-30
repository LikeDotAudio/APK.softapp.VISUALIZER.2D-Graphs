# 2D Graphs Visualizer (`VISUALIZER.2D-Graphs`)

> 📊 **2D Graphs** — the launcher entry for the Scanalyzer's "2D" screen: a UCS category pie, a category/subcategory bar chart, and two scatter plots of `.PEAK` features, over whatever the scope bar has narrowed the library to.

---

## 🧩 Architectural Role
* **Family**: VISUALIZER
* **Category**: Scanalyzer / 2 · Views (`display.json` `group` / `subGroup`)
* **Pipeline Stage**: `10` (`display.json` `stage`) — a view over analysis results already produced by `PROCESSOR.SampleAnalyzer`
* **Type**: `visualizer` launcher manifest — this repository holds no executable code

---

## ⚙️ Repository Overview
A standalone Git repository, mounted as a submodule at `PODS/POD.THIN/Softapps/VISUALIZER/VISUALIZER.2D-Graphs` in the APK.audio monorepo. It contains two files:

| File | What it is |
|---|---|
| `display.json` | The launcher entry (`id: Scanalyzer_2D`, `kind: visualizer`, `autostart: false`) |
| `README.md` | This file |

### Where the screen actually lives
The UI is the **Stats tab** of the Scanalyzer single-page app, `PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front` — `src/components/StatsTab/StatsTab.tsx` (React + Recharts), tab id `stats`, labelled "2D". The launcher entry is a pointer — `display.json` `route` `#/scanalyzer-2d` — so it opens the OS window `PODS/POD.THIN/OS/Scanalyzer 2D/`, which frames the built app at:

```
APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/stats
```

`?solo=1` (see `Web_Front/src/soloWindow.ts`) draws just this one screen, without the app's header and tab strip, because the OS window already names it.

What the Stats tab shows:
* **UCS Categories** — pie of record counts per UCS category.
* **Category / Subcategory bar chart** — categories, or the subcategories of the selected category.
* **Scatter A** and **Scatter B** — each axis picks one of: Pitch, Brightness, Length, Complexity, Harmonicity, Attack, Sustain, BPM, Transients, Cluster, Crest Factor, Flatness, RMS, ZCR (fields of the `.PEAK` record).

### Manifest fields
* **`arraysIn`**: `feature_vectors`, `peak_records` — the `.PEAK` records the Scanalyzer has loaded.
* **`dataOut`**: `scatter_selection`, `distribution_stats` — descriptive labels; no code in the monorepo reads `arraysIn`, `dataOut` or `dataChannels`.
* **`dataChannels`**: `APK.audio/Gui/Display/Scanalyzer_2D` is the display's topic. `apkos/scanalyzer/handoff` names the solo-window hand-off, which is not an MQTT topic: it is `window.parent.postMessage({ apkos: 'scanalyzer', … })`, answered by `PODS/POD.THIN/OS/Scanalyzer/hand-off/scanalyzer-hand-off.js`.

The same entry also exists in the OS tree as `PODS/POD.THIN/OS/Scanalyzer 2D/display.json` and in `OS/system/displays.json`.

---

## 🚀 Usage & Integration
* **Web Portal Entry**: `#/scanalyzer-2d` (the OS window), framing `…/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/stats`
* **Remote Repository**: https://github.com/LikeDotAudio/APK.softapp.VISUALIZER.2D-Graphs.git

Nothing to build, run or test here; to change the screen, work in the Scanalyzer app; the WEB.Frontend-Assets image builds its `dist/`.

---

## 🏛 Philosophy

* **One app, many windows.** The OS files each Scanalyzer screen as its own display, and every one frames the same build with `?solo=1#/<tab>` rather than shipping a second copy of the view (`OS/Scanalyzer 2D/display.json` `app`; this folder's `route`; `Web_Front/src/soloWindow.ts`).
* **Push sideways, not inward.** In solo mode, "examine this" asks the shell to open the Examiner window instead of switching its own tab (`Web_Front/src/soloWindow.ts`).
* **A manifest, not a module.** This repository declares where the screen is and what it takes in; the code lives in exactly one place.

---

## 📚 Wiki
The depth lives in the wiki: [Documentation/README.md](Documentation/README.md) — principles, architecture, delivery.

## 🛣 Plans
Plans live only in the monorepo roadmap: `Documentation/🛣Roadmap/roadmap.htm`.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
