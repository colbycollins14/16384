# 16384 v1.1
A dependency-free, mobile-first tile merging game. Default board: 5×5. Also supports 4×4 and 6×6, each with its own saved game and best score.

## Deploy with GitHub Pages
1. Create a public repository named `16384` at https://github.com/new (a public repository supports free GitHub Pages).
2. Extract the ZIP. In the repository, choose Add file → Upload files and upload the contents of the extracted folder, not the folder itself. Commit to `main`.
3. Open Settings → Pages. Under Build and deployment select Deploy from a branch, then `main` and `/ (root)`. Save.
4. When GitHub reports the deployment successful, open `https://YOUR-USERNAME.github.io/16384/` in Safari.
5. On iPhone, use Share → Add to Home Screen (enable Open as Web App if offered). Open the app once while online so the offline cache can populate.

## Rules
Swipe in four directions. Equal tiles merge once per move. A move that changes nothing spawns nothing. 16384 is a milestone, not a stopping point.

| Board | Starting tiles | Spawn per valid move | Merge points per reward |
|---|---:|---:|---:|
| 4×4 | 2 | 1 | 2048 |
| 5×5 | 3 | 1 | 4096 |
| 6×6 | 4 | Alternating 1, 2 | 8192 |

Spawns are limited by available empty spaces. Classic 4×4 always spawns 90% 2 and 10% 4. Larger boards use exactly two spawn values, upgraded permanently for the run (unless undone):

| Milestone | Common (90%) | Rare (10%) |
|---|---:|---:|
| Start | 2 | 4 |
| 512 | 4 | 8 |
| 2048 | 8 | 16 |
| 8192 | 16 | 32 |
| 32768 | 32 | 64 |
| 131072 | 64 | 128 |

The pattern continues every fourfold increase in milestone. On upgrade, every remaining nonzero tile below the new minimum is promoted to that minimum, without score or reward points. Promotion happens after the slide and before spawning; it does not merge tiles automatically. Deleting high tiles never lowers the unlocked tier. Undo restores the prior tier, board and rewards.

## Updating from v1.0
Replace the repository files with this release and commit to the same branch. The offline cache version has been bumped. Close and reopen the web app after deployment (online); an additional reload may be needed. Existing saves and scores are retained; older saves infer their starting tier from the current board, as v1.0 did not track historical milestones. Older scores are not directly comparable with the new balance.

Each power starts with one charge and caps at five. Rewards cycle Undo → Swap → Delete. Undo restores the last action, including score and reward state, spending a charge that existed before that action. Only one action can be undone in succession. Swap exchanges two different occupied tile values. Delete removes all tiles matching a selected tile, after confirmation. Power-ups don't spawn tiles or award points. Best score records the highest achieved score, even after undo. Saves are local to the browser/app and can be lost if site data is cleared. No server or analytics.

## Development
Run `node test.cjs` for engine assertions. To preview on a computer run `python3 -m http.server 8000` in this directory and open `http://localhost:8000`. Offline service worker installation requires HTTPS on a phone. When deploying updates, increment the CACHE version in `sw.js`.

The balancing is an initial design, not empirically tuned. Engine assertions and JavaScript syntax were checked; actual iPhone Safari testing has not been performed.

## v1.2 animation update
Upload the seven files in the update ZIP to the root of the existing repository, commit to main, and wait for Pages deployment. Open the app online, close and reopen if needed. Saves use the unchanged localStorage key. Animation options are under the ? help dialog: Fast, Smooth, Off. Reduced-motion preferences override these settings. Visual effects do not delay game moves. Physical Safari testing is still needed.
