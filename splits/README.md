# Benchmark Splits

This directory contains the official COCO-style split annotation files for EgoMaize:

| File | Images | Plant instances | Purpose |
| --- | ---: | ---: | --- |
| `instances_train.json` | 211 | 2,892 | Training split |
| `instances_val.json` | 45 | 628 | Validation split |
| `instances_test.json` | 45 | 472 | Test split |

The three files cover all 301 images in the current data-only release. Image paths in each JSON file are relative to the dataset root, for example `images_raw/image_100_20260328183738.jpg`.

The files follow the COCO instance annotation structure and include additional fields used by EgoMaize, including:

* `ignore_annotations`: ignore-region annotations for heavily occluded or ambiguous image areas.
* `fragment_segmentations`: visible fragment polygons associated with an amodal plant instance.
* `attributes`: per-instance attributes exported from the annotation pipeline.

The image data is distributed separately through the Baidu Netdisk link in the repository root README.
