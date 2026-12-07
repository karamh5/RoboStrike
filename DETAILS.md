<p align="center"><img src="assets/banner.svg" alt="RoboStrike" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-ff4d6a?style=for-the-badge&logo=python&logoColor=white&labelColor=2b0d14" alt="Python">
  <img src="https://img.shields.io/badge/YOLO-ff4d6a?style=for-the-badge&logo=ultralytics&logoColor=white&labelColor=2b0d14" alt="YOLO">
  <img src="https://img.shields.io/badge/OpenCV-ffc857?style=for-the-badge&logo=opencv&logoColor=12070a&labelColor=2b0d14" alt="OpenCV">
  <img src="https://img.shields.io/badge/PyTorch-ffc857?style=for-the-badge&logo=pytorch&logoColor=12070a&labelColor=2b0d14" alt="PyTorch">
  <img src="https://img.shields.io/badge/RoboMaster-ffffff?style=for-the-badge&labelColor=2b0d14" alt="RoboMaster">
</p>

<p align="center"><img src="assets/stats.svg" alt="RoboStrike at a glance" width="100%"></p>

<h3 align="center">The eyes of HEAT Robotics' RoboMaster battle robot.</h3>

RoboStrike is the computer vision stack for HEAT's entry in the **ARC 2027** RoboMaster 1v1 Infantry competition. A robot that fires at armor plates from several meters away needs to find them in every frame, tell red from blue, and read the plate number, all while the plate is moving. This repository holds the datasets, training runs, models and tools that do it, built up in three stages.

---

## The three models

| | Model | Job | mAP50 | mAP50-95 | Precision | Recall |
|---|---|---|---|---|---|---|
| **M1** | Armor detector | Find the armor plate | **0.990** | 0.528 | 0.977 | 0.953 |
| **M2** | Number detector | Read `red_3`, `blue_3`, `other` | **0.966** | 0.790 | 0.940 | 0.951 |
| **M3** | Motion-blur fine-tune | Same job on blurred, fast-moving plates | **0.970** | **0.797** | 0.951 | 0.943 |

All three are YOLO detectors trained with Ultralytics. M2 grows the single-class armor task into color-and-number reading at a higher input resolution (800 px). M3 continues from M2 with synthetic motion blur added to the training images, so the detector keeps its footing when a plate spins past.

<p align="center"><img src="assets/training.png" alt="mAP per epoch for the three models" width="100%"></p>

## What it sees

<table>
  <tr>
    <td width="50%"><img src="runs/detect/m1_armor/val_batch0_pred.jpg" alt="M1 armor detections"><br><sub><b>M1.</b> Armor plates found on held-out frames</sub></td>
    <td width="50%"><img src="runs/detect/m3_blur/val_batch0_pred.jpg" alt="M3 number detections"><br><sub><b>M3.</b> Plate color and number on held-out frames</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="runs/detect/m3_blur/confusion_matrix_normalized.png" alt="M3 confusion matrix"><br><sub><b>M3 confusion matrix</b></sub></td>
    <td width="50%"><img src="runs/detect/m3_blur/BoxPR_curve.png" alt="M3 precision-recall curve"><br><sub><b>M3 precision-recall curve</b></sub></td>
  </tr>
</table>

## The pipeline

```mermaid
flowchart LR
    A["Match clips"] --> B["extract_frames.py<br/><i>one folder per clip</i>"]
    B --> C["Label in Roboflow"]
    C --> D["add_motion_blur.py<br/><i>blurred copies, same boxes</i>"]
    D --> E["YOLO training<br/><i>M1 → M2 → M3</i>"]
    E --> F["m1_detect.py<br/><i>camera · video · screen</i>"]
    F --> G["pixel position<br/>→ yaw/pitch error"]
    G --> H["STM32 → gimbal"]
```

The last two stages are the robot's side of the loop: the detector's pixel position becomes a yaw and pitch error that the STM32 turns into gimbal motion. The design target is **under 50 ms** from camera to board. The camera is a global-shutter Arducam OV9281 and the compute is an NVIDIA Jetson Orin Nano Super.

## Quick start

```bash
git clone https://github.com/karamh5/RoboStrike.git
cd RoboStrike
python -m venv .venv
source .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install ultralytics opencv-python pyyaml
```

Run the baseline armor detector:

```bash
python scripts/m1_detect.py 0                  # camera or capture card index
python scripts/m1_detect.py clip.mp4           # video file
python scripts/m1_detect.py screen             # screen capture
python scripts/m1_detect.py clip.mp4 --conf 0.30 --save demo.mp4
```

Train on the armor dataset:

```bash
yolo detect train model=yolo26n.pt data=data/data.yaml epochs=50 imgsz=640
```

Build the three-class number dataset and add motion blur to the training images:

```bash
python scripts/remap_to_3_classes.py PATH_TO_MULTICLASS_DATASET number_data
python scripts/add_motion_blur.py number_data --fraction 0.3
yolo detect train model=yolo26n.pt data=number_data/data.yaml epochs=80 imgsz=800
```

## Repository layout

```
RoboStrike/
├── data/        armor dataset: train 390 · valid 100 · test 50 images
├── models/      m1_baseline_armor.pt, robostrike_number3_v0.pt
├── runs/        training curves, confusion matrices and predictions
│   └── detect/  m1_armor · m2_number · m3_blur
├── scripts/     extract_frames, add_motion_blur, remap_to_3_classes, m1_detect
├── demos/       demo videos (local, not tracked)
├── weights/     base YOLO weights (local, not tracked)
└── assets/      README images
```

## Data

The armor dataset is **Dataset_Robomaster** from Roboflow Universe, licensed **CC BY 4.0**: [universe.roboflow.com/dataset-ftisp/dataset_robomaster](https://universe.roboflow.com/dataset-ftisp/dataset_robomaster).

## Context

RoboStrike is HEAT Robotics' first year in ARC. Competition is June and July 2027 under the RoboMaster ruleset, and the vision subsystem has to pass the final robot assessment: 50 shots at a small plate from 5 m.
