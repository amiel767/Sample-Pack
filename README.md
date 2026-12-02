# Sample Packs

Audio pack assets for **SoundStage Mixer**, published outside the APK.

## How the app fetches a pack

1. The app reads [`manifest.json`](manifest.json) from `main`.
2. Each entry carries `id`, `name`, `instrument`, `size`, `sha256` and `url`.
3. The app downloads `url` and verifies `sha256` before installing.
4. A pack already present on the device is skipped, so a download only fetches what is missing.

`manifest.json` is the single source of truth. The release tag inside the URLs is an
implementation detail; the app never reads a tag directly.

## Contents

| Instrument | Packs | Size |
|---|---|---|
| Piano | 8 | 344 MB |
| Electric piano | 10 | 194 MB |
| Pad | 8 | 30 MB |
| Sax | 4 | 20 MB |
| Drumstation | 2 | 8 MB |
| Brass | 1 | 19 MB |
| Strings | 1 | 8 MB |
| **Total** | **34** | **636 MB** |

## Publishing a pack

1. Build the pack binary.
2. Add or replace its entry in `manifest.json`, taking `size` and `sha256` from the file.
3. Upload the asset to the current release. Releases here are immutable, so a changed
   set ships under a new tag and every URL in the manifest moves with it.
4. Commit `manifest.json`.

`tools/samplepack/` in the app repository automates steps 2 and 3.

## Licence

Codes, samples and artwork were produced by the project team and by independent
contributors supporting the project.
