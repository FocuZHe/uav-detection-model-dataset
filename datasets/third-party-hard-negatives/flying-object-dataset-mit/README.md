# Flying Object Dataset hard-negative subset

Contains 145 airplane, helicopter, or bird images used as hard-negative samples in the optical-day-night-960-v1 training run. Every image is paired with an empty YOLO label because it is a non-UAV example.

The upstream repository distributes the dataset under the MIT License. `LICENSE.txt` preserves the license notice. `ATTRIBUTION.csv` identifies each sample, its source path, the paper citation, and the SHA-256 digest.

Upstream dataset: https://github.com/sekilab/FlyingObjectDataset

Citation: Takehiro Kashiyama, Hideaki Sobue, Yoshihide Sekimoto, “Sky Monitoring System for Flying Object Detection Using 4K Resolution Camera,” Sensors 2020, 20(24), https://doi.org/10.3390/s20247071.

Changes: images were selected from the upstream dataset, converted to JPEG training representation, renamed by content hash, and paired with empty YOLO labels.
