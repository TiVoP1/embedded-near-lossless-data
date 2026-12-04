# Learned Embedded Near-Lossless Image Coding with Multiple Error Bounds over Frozen Codecs: data

Per-image results behind every table and number of the manuscript "Learned Embedded Near-Lossless Image Coding with
Multiple Error Bounds over Frozen Codecs" by Tomasz Płonka (Faculty of Electrical Engineering, Warsaw University of
Technology), submitted for publication.

## Contents

| Path | What |
|---|---|
| `data/results/g1/` | 232 CSV files (UTF-8, one header row, 12.1 MB); 32 of them have a `.meta.json` provenance sidecar |
| `data/README.md` | the file groups, the tables each group feeds, the bounds of the three ladders (U6, M5, T5) and the column schemas |
| `data/checkpoints.csv` | the 56 checkpoint files the results come from: path, size, SHA-256 |
| `data/datasets.sha256` | SHA-256 of the 24 Kodak images and the 41 CLIC 2020 Professional validation images as used |

Most files hold one row per image, rate point of the frozen base codec and prefix of the embedded stream: the bytes of
the real stream up to that prefix and the maximum per-pixel error measured after decoding it. The reference coders
(DLPR, JPEG-LS NEAR, JPEG 2000, JPEG XL) are in `data/results/g1/recon/`. The folder name `g1` is the project's name
for this line of work.

The test images are not redistributed; the checksums identify the files used.

## Code and checkpoints

The code (evaluation, training and the table generator) and the checkpoints (4.6 GB) are available to the editors and
reviewers on request and will be made public, archived with a DOI, upon publication of the article. Paths such as
`scripts/g2_registry.py` in `data/README.md` refer to that code repository.

## License

CC BY 4.0 (see `LICENSE`).

## Citation

T. Płonka, "Learned Embedded Near-Lossless Image Coding with Multiple Error Bounds over Frozen Codecs," submitted for
publication, 2026. Data: https://doi.org/10.5281/zenodo.24832276 (version v1.0; all versions:
https://doi.org/10.5281/zenodo.24832275).
