# Rules for this repo

## generated/ is read-only

Files under `generated/` are script outputs from other repos (currently `symptom-tree`, folder `out/`).

- **Never edit, reformat, restyle or "fix" anything in `generated/`**, not even typos or broken links.
- Changes belong in the source repo. To refresh: `scripts/sync-generated.sh ../symptom-tree`, then commit with a message starting `sync:`.
- `generated/SHA256SUMS` is written only by the sync script. CI (`protect-generated`) fails if a file differs from it.
- Link to these files from other pages; do not copy their content into new files.

## Concept first (Alex, 3 Dec 2026)

This repo is an outer ring. The concept lives in `../ema-ui-library/konzeption/` (start with its `README.md`); the prototype is `../ema-ui-library`. A presentation states nothing of its own about what holds: it takes it from the concept and links to it. If a slide needs something the concept does not say, the concept is written first.
Custom scores and the symptom tree: what holds is `../ema-ui-library/konzeption/custom-scores/KONZEPT.md`. The symptom-tree material under `generated/` is the earlier tree (V1, closed 2 Nov 2026).

## Everything else

- Docs are bright, self-contained `.html` pages (see README.md for conventions and stable IDs).
- Claude may commit and push in this repo.
