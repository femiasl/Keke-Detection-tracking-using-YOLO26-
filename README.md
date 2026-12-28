# Lagos Traffic Cam: Keke Detection and Tracking

Detects and tracks keke (tricycles) in road video using a YOLO26n model trained with Ultralytics.

![Tracking demo](assets/demo.gif)

*Clip from an earlier training run.*

## Results
Measured on 120 held-out images (132 keke instances):

| Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---|
| 0.87 | 0.83 | 0.88 | 0.75 |

The held-out images were also used to select the best weights, and there is no separate test set. Treat these as validation scores, not proof of real-world performance.

![Training curves](assets/results.svg)

![Confusion matrix](assets/confusion_matrix.svg)

## How it works
1. Unpacks a labelled keke dataset and holds out a validation set.
2. Fine-tunes `yolo26n.pt` for up to 30 epochs at 640 px.
3. Tracks detections across video frames and exports an MP4.
4. Saves the trained weights and video to Google Drive.

## Run it
1. Open `notebooks/keke_detection_tracking.ipynb` in Google Colab and select a T4 GPU.
2. Download the [keke-napep dataset (version 3)](https://universe.roboflow.com/cv-9mvzg/keke-napep/dataset/3) in YOLOv8 format and upload the zip to `/content`.
3. Run all cells. Upload a video when prompted.

## Limitations
- One class only (`keke`). It does not detect cars, buses or motorcycles.
- Small dataset, so accuracy may drop with new camera angles, night scenes or crowded roads.
- Tracking quality has not been formally measured.

## Credits
- Dataset: [keke-napep](https://universe.roboflow.com/cv-9mvzg/keke-napep/dataset/3) on Roboflow Universe, CC BY 4.0.
- Model and tracking: [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) (AGPL-3.0).
