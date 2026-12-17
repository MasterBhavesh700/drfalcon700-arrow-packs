# DRFALCON700 ARROW: download packs

Full-quality media for the DRFALCON700 ARROW app, downloaded inside the app like game bundles
(Profile → Download packs → HD video packs, or "Get HD" in Storytime).

- `packs.json`: the list of packs the app reads (title, version, and for each file its size and sha256 check).
- `hd/v2/`: HD (1080p) videos, silent, H.264, ready to stream. Made from the original files with
  `ffmpeg -i in.mp4 -an -c:v libx264 -preset slow -crf 27 -profile:v high -level 4.1 -pix_fmt yuv420p -movflags +faststart out.mp4`
  (about one third of the original size; looks the same on a phone).

Rules:
- Files are never replaced in place. A better file goes into a new folder (`hd/v2/…`) and the pack's
  version goes up, so phones that kept the old file see "Update".
- Only the app's own art and media. No study data, no map data, nothing private.
- Built with `scripts/packs/buildHdPacks.mjs` in the app's main repository.

Served by GitHub Pages: https://masterbhavesh700.github.io/drfalcon700-arrow-packs/packs.json
