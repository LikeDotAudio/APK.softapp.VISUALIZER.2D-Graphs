# 🔍 Architecture audit — VISUALIZER.2D-Graphs (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
A Launch Pad *place*: the folder the "2D Graphs" tile sits in. It owns no code and no manifest — `README.md` plus its wiki (12 tracked files, all Markdown). Everything was read.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| OS display `PODS/POD.THIN/OS/Scanalyzer 2D/display.json` | that display's `"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.2D-Graphs"` names this folder | Conformist (the OS display is the one source) |
| WEB.OsApi walker (`launcher_mirrors()` / `walk_project()`) | reads the OS display and mirrors it into this folder's tile | Customer–Supplier (WEB.OsApi supplies) |
| SCANALYZER.Like.audio | the OS window frames its `Web_Front/dist/index.html?solo=1#/stats` | none from this repo — reached through the OS |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 3 | No code and no file reference out; the dependency points *in* (the OS display names this folder). |
| Boundary Integrity | 3 | Nothing to leak: no library, no payload. |
| Duplication Control | 3 | The duplicate `display.json` was removed (commit `19a402a`); one source remains. |
| Testing & Contracts | 3 | Nothing executable to test; the smoke page checks the only fact this repo owns (pushed). |
| Change management | 3 | README says exactly where to change the tile and what to regenerate (`build_os_manifests.py`); history of the removed copy is pointed to (`cd65efb`). |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Good — single source.** The tile is generated from the OS display, not described twice. `README.md` ("The tile is generated from the OS display, not described here"). The previous copy drifted and was deleted (`git show 19a402a`).
2. **Good — the change path is written down.** `README.md` § "Change it": edit `PODS/POD.THIN/OS/Scanalyzer 2D/display.json`, run `PODS/POD.THIN/WEB.Frontend-Assets/.apk.scripts/build_os_manifests.py`; moving the folder means changing the display's `launcher`.
3. **Note — coupling is by folder name.** The OS display addresses this repo by path (`APK:Softapps/VISUALIZER/VISUALIZER.2D-Graphs`). That is the house launcher convention, not a defect; renaming the folder is a two-repo change and the README says so.
4. Smoke: [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md) — PASS 1/1 (HEAD on origin).
