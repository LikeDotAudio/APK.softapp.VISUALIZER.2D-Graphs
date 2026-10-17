# 2D Graphs Visualizer (`VISUALIZER.2D-Graphs`)

> **Type**: `visualizer` Softapp Launcher Manifest Entry  
> **Target App Route**: `APK:Softapps/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/stats`

---

## 📌 Architectural Purpose & Role

This directory serves as a **Softapp Launcher & Manifest Declaration** for the APK.audio WebPortal launcher.

### Why this directory contains no standalone executable source code:
- **UI & Frontend Implementation**: Built directly within the consolidated Single-Page Application (SPA) frontend in [`Scanalyzer.Like.audio`](../SCANALYZER.Like.audio/Web_Front) and loaded via deep-link routes (e.g. `APK:Softapps/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/stats`).
- **Backend / DSP Engine**: Feature extraction and data processing are handled by high-performance Rust WASM engines in `oaRustCore` or centralized Python MQTT storage services.
- **Manifest Definition**: This folder registers `2D Graphs Visualizer` on the WebPortal launch grid via `display.json`.

---

## ⚙️ Manifest Metadata

- **Description**: EXECUTION: DEVICE UNDER TEST — Flat read distributions and 2D scatter plot statistics across whatever scope bar has narrowed the corpus to.
- **Arrays In**: `['feature_vectors', 'peak_records']`
- **Data Out**: `['scatter_selection', 'distribution_stats']`
- **Data Channels**: `['APK.audio/Gui/Display/Scanalyzer_2D', 'apkos/scanalyzer/handoff']`
