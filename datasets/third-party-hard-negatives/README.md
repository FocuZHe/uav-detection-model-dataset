# Third-party hard-negative samples

This folder publishes 420 third-party images that were used as empty-label hard negatives in the optical-day-night-960-v1 training run. Each image has a corresponding empty YOLO label.

| Source | Published images | License and attribution |
| --- | ---: | --- |
| Open Images V7 | 254 | Per-image CC BY 2.0 metadata and author/title/source credit in `open-images-cc-by-2.0/ATTRIBUTION.csv` |
| IBERBIRDS | 21 | CC BY 4.0, dataset creators credited in `iberbirds-cc-by-4.0/ATTRIBUTION.csv` |
| Flying Object Dataset | 145 | MIT License and paper citation in `flying-object-dataset-mit/` |

Keep the attribution records and license files with the images. `SHA256SUMS.txt` verifies every published image. Source counts and remaining withheld/pending counts are in `SOURCE_COUNTS.json`.

The 907 third-party-source training samples are accounted for by source. The remaining samples are not bundled here while redistribution permission or complete per-image metadata is unresolved: Open Images training split 383, FGVC-Aircraft 65, FBD-SV-2024 29, Matterport Balloon 10. One additional training sample has no verified origin. These samples remain available through the original source links in the repository's `THIRD_PARTY_DATA.md`.
