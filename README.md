# Industrial AOI Synthetic Defect Dataset — Bolted Metal Flange

Synthetic RGB-D dataset for **Automated Optical Inspection (AOI)**, rendered 100% in headless **Blender Cycles** (`1024×1024`) with automated 10-point quality control.

![QC Contact Sheet](assets/qc_contact_sheet.png)

## Downloads

| Edition | Images | License | Link |
| :--- | :---: | :--- | :--- |
| **Free Sample (v0.3.1)** | 50 (OK + NG) | CC BY 4.0 | [Kaggle](https://www.kaggle.com/datasets/studioozk/aoi-synthetic-defect-dataset-bolted-flange) / [Hugging Face](https://huggingface.co/datasets/studioozk/aoi-bolted-flange-sample-v0.3.1) |
| **Full Commercial Pack** | 2,000 | Commercial | [Gumroad](https://studioozk.gumroad.com/l/aoi-bolted-flange-dataset-2000) |

## Dataset Specifications

- **Resolution:** `1024 × 1024` RGB PNG
- **Modalities:** RGB, 16-bit Depth (`uint16`), Instance Segmentation Masks, YOLO `.txt` labels, COCO JSON (`coco_instances.json`)
- **Defect Classes (4):** `missing_bolt`, `scratch`, `dent`, `stain`
- **Interactive Preview:** Run directly in browser via [Kaggle Quickstart Notebook](https://www.kaggle.com/datasets/studioozk/aoi-synthetic-defect-dataset-bolted-flange/code)

## Quickstart (YOLOv8 / Ultralytics)

After downloading the free sample or full pack, train a baseline detector with:

```bash
pip install ultralytics
yolo detect train data=dataset.yaml model=yolov8n.pt imgsz=1024 epochs=50
```

## Note

*This repository is an index and quickstart reference for the dataset. Provided as-is (no active support or maintenance).*
