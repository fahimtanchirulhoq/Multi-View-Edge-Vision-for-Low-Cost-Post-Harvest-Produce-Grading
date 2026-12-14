# Open-Source Potato Dataset Reference Guide

This document catalogs publicly available open-source datasets and reference resources for training and evaluating potato defect detection, quality grading, and size estimation models. Datasets are grouped into two tiers based on annotation readiness.

---

## Tier 1 — YOLO-Annotated Datasets (Download-Ready)

These datasets from Roboflow Universe provide bounding boxes or segmentation masks in YOLO format and can be used directly for object detection/segmentation training.

| # | Dataset | Images | Key Classes | Format | Link |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **T1-1** | Potato Detection (Vegetable Quality Detection) | 5,650 | Healthy, Sprouted, Damaged, Defected | YOLOv8 TXT, COCO JSON | [Roboflow](https://universe.roboflow.com/vegetable-quality-detection/potato-detection-3et6q) |
| **T1-2** | Potato Detection (Workspace 8.9k) | 8,914 | Potato, Damaged, Defected | YOLOv8 TXT, COCO JSON | [Roboflow](https://universe.roboflow.com/workspace-tedkk/potato-detection-phjcg) |
| **T1-3** | Potato Classification (Potato Defect Detection) | 1,494 | Healthy + Defect classes | YOLOv8 TXT, COCO JSON | [Roboflow](https://universe.roboflow.com/potato-defect-detection/potato-classification-s4djh) |
| **T1-4** | Rotten and Healthy Potatoes (Sortron) | 834 | Rotten, Healthy | Instance Segmentation (YOLO-seg) | [Roboflow](https://universe.roboflow.com/sortron/rotten-and-healthy-potatoes) |
| **T1-5** | `od_potato` (Soft Rot + Blackspot Bruising) | 109 | Soft Rot, Blackspot Bruising, Healthy | YOLOv8 TXT, COCO JSON | [Roboflow](https://universe.roboflow.com/sugarcane-hh5jt/od_potato) |

### Additional Roboflow Explorations
- [Potato Inspection (techno-soft)](https://universe.roboflow.com/techno-soft/potato-inspection/browse?queryText=&pageSize=50&startingIndex=0&browseQuery=true)
- [Potato Defect (crack-detection-ojdmx)](https://universe.roboflow.com/crack-detection-ojdmx/potato-defect/browse?queryText=&pageSize=50&startingIndex=0&browseQuery=true)

---

## Tier 2 — Academic Research Repositories (Classification / High-Res)

These datasets come from Mendeley Data and Zenodo. Most are folder-classified (suitable for classification backbones like `YOLOv8n-cls`, or convertible to detection via Roboflow annotation).

| # | Dataset | Platform | Images | Key Classes | DOI / Link | Notes |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **T2-1** | **Diamant Potato Dataset (Dhaka, Bangladesh)** | Mendeley Data | 4,110 (2,386 ROI + 1,724 Defect) | Scab, Rot, Greening, Mechanical Damage | [`10.17632/4vty9rz7zw.1`](https://data.mendeley.com/datasets/4vty9rz7zw) | Collected in Dhaka markets; `3000×3000 px` JPG; bbox + segmentation, pre-split `75/10/15`. Strongest match for local domain relevance. |
| **T2-2** | **PotatoCare (10-Class Disease Dataset)** | Mendeley Data | 10,117 | Black Scurf, Blackleg, Blackspot Bruising, Brown Rot, Common Scab, Dry Rot, Healthy, Pink Rot, Soft Rot, Misc. | [`10.17632/7vm7xskfg4.2`](https://data.mendeley.com/datasets/7vm7xskfg4) | Widest disease variety publicly available (v2, 2025). Folder-classified. |
| **T2-3** | **Hybrid Potato Tuber Dataset** | Zenodo | 36,000 | Good Condition, Defective (cuts, sprouted, rotten) | [Zenodo 20616991](https://zenodo.org/records/20616991) | Largest open tuber dataset (`224×224 px`, pre-split `64/16/20`). Suitable for pre-training. |
| **T2-4** | **Potato Disease Recognition Dataset** | Mendeley Data | 3,465 (495 original + augmented) | Healthy, Blackspot Bruising, Soft Rot, Brown Rot, Dry Rot | [`10.17632/pmbc875pr7.1`](https://data.mendeley.com/datasets/pmbc875pr7) | Local Bangladesh context (DIU + JU); folder-classified with standard augmentations. |
| **T2-5** | **Potato Crop Disease Augmentation Dataset** | Mendeley Data | — | Common Scab, Dry Rot, Gangrene, Violet Root Rot, Healthy | [`10.17632/2rsrxwck2r.1`](https://data.mendeley.com/datasets/2rsrxwck2r) | Useful for rare-class oversampling experiments. |

---

## Tier 2 → YOLO Detection Conversion Workflow

To use folder-classified Tier 2 datasets with object-detection models (rather than pure image classification):
1. Download the dataset archive from Mendeley Data or Zenodo.
2. Create an Object Detection project in Roboflow and upload images (folder names map to class labels).
3. Annotate bounding boxes (manual or Label Assist).
4. Generate a version with reproducible train/val/test splits and controlled augmentations.
5. Export in **YOLOv8 TXT** format, verify `data.yaml`, and train.

---

## Size Grading via Calibrated Bounding Box Area (Future Work)

Public datasets generally lack universal `Small / Medium / Large` labels because apparent pixel size depends on camera height, focal length, and resolution. Size grading can be implemented at inference time using calibrated bounding-box area (`w_px × h_px`):

| Grade | Reference Diameter | Example Area (`640×640` @ ~60 cm height) |
| :--- | :--- | :--- |
| **Small** | `< 57 mm` | `< 8,000 px²` |
| **Medium** | `57 – 76 mm` | `8,000 – 18,000 px²` |
| **Large** | `> 76 mm` | `> 18,000 px²` |

*Note: Pixel-area thresholds above are illustrative and must be recalibrated using 3 reference tubers of known diameter under the final fixed camera geometry.*

---

## Related Open Reference Projects
- [Capstone Reference Repository (`az1men/capstone`)](https://github.com/az1men/capstone)
- [Reference Thesis / Paper (Nazarbayev University Repository)](https://nur.nu.edu.kz/handle/123456789/8885)
