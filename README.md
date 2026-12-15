# Pocket Planet · Little Galaxy Collection (V7)

A lightweight one-minute browser arcade game. Drag around the planet or use the arrow keys to catch cosmic treasures with the golden arc. Catch cosmic gifts, avoid meteors, and evolve your world. No backend or external dependencies.

## V7 updates
- LocalStorage + IndexedDB mirror, automatic recovery and per-world maximum-score merging. Original keys retained.
- JSON backup/restore; storage status shows whether writes succeeded. Same browser and origin only; clearing all site data or using private browsing can remove both copies.
- A round must finish before its score is saved; unfinished rounds are not resumed.

## V6 updates
- Ten more distinct palettes across terrain, vegetation, cliffs, landmarks, sky, postcards, and collection thumbnails. Original isometric geometry and gameplay retained.
- V5 localStorage keys retained to preserve existing records on the same origin.

## Gameplay and collection features
- Independent random draws from ten worlds (equal probability, repeats allowed).
- Finish a round to unlock that world and record its score. Replaying a discovered world only replaces its personal best when the new score is higher.
- My Little Galaxy: a 2×5 collection gallery, with rendered miniature worlds, best scores, and new-world/new-best highlights.
- One Save my planet collection button exports a single 1080×1850 PNG containing the current world and all ten collection slots.
- Records persist in local browser storage when allowed; older V3 discoveries on the same origin are retained, without inventing missing per-world scores. Scores do not sync across devices or sites.
- Meteors begin after 7 seconds, with a probability of 16–20% per normal spawn; collisions cost up to 80 points and reset combos, but never reduce visual evolution or end a round. Cosmic gifts, speed and ten visual themes are unchanged.

## GitHub Pages deployment
1. Create or open a repository, e.g. `pocket-planet`.
2. Upload `index.html` and optionally `README.md` to its root; commit to `main`.
3. Open Settings > Pages. Under Build and deployment choose Deploy from a branch; select `main` and `/ (root)`, then Save.
4. Once published, use the actual URL shown by GitHub Pages (typically `https://YOUR-USERNAME.github.io/pocket-planet/`).

For local play, open `index.html` in a modern browser. Storage and sharing/download behavior depend on browser and system support. A GitHub Pages link has its own storage, separate from local-file testing.
