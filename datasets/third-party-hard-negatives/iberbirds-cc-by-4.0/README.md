# IBERBIRDS hard-negative subset

This folder contains 21 bird images used as negative samples in the optical-day-night-960-v1 training run. Each image has an empty YOLO label because it is a non-UAV example.

Source dataset: IBERBIRDS: A dataset of flying bird species present in the Iberian Peninsula, https://doi.org/10.5281/zenodo.15090760. The Zenodo record identifies the dataset license as Creative Commons Attribution 4.0 International (CC BY 4.0).

Attribution: Paula Rodríguez, Rubén Parte Pombo, Guillermo A. González Morales, Oscar D. Pedrayes, Ruben Usamentiaga, Alejandra Gacho, and Darío Santos Lois, IBERBIRDS, 2025, https://doi.org/10.5281/zenodo.15090760.

Changes: selected 21 images from the source dataset, converted them to the JPEG training representation, assigned content-hash filenames, and paired them with empty YOLO labels. Per-file source paths and SHA-256 values are in `ATTRIBUTION.csv`.

License: CC BY 4.0 applies as stated by the upstream Zenodo record.
