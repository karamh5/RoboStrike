<p align="center"><img src="assets/banner.svg" alt="ROBOSTRIKE" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-ff4d6a?style=for-the-badge&logo=python&logoColor=0b0d10&labelColor=14181d" alt="Python">
  <img src="https://img.shields.io/badge/YOLO-ff4d6a?style=for-the-badge&logo=ultralytics&logoColor=0b0d10&labelColor=14181d" alt="YOLO">
  <img src="https://img.shields.io/badge/OpenCV-ff4d6a?style=for-the-badge&logo=opencv&logoColor=0b0d10&labelColor=14181d" alt="OpenCV">
  <img src="https://img.shields.io/badge/PyTorch-ff4d6a?style=for-the-badge&logo=pytorch&logoColor=0b0d10&labelColor=14181d" alt="PyTorch">
</p>

<h3 align="center">The eyes of HEAT Robotics' RoboMaster robot.</h3>

<p align="center"><img src="runs/detect/m3_blur/val_batch0_pred.jpg" alt="Armor plate color and number detected on held-out frames" width="100%"></p>

RoboStrike is the vision stack for HEAT's entry in the ARC 2027 RoboMaster 1v1 Infantry competition. A robot that fires at armor plates from several meters away has to find each plate, tell red from blue and read its number, while the plate is moving.

## Three models, one pipeline

| | Model | Job |
|---|---|---|
| **M1** | Armor detector | Find the armor plate |
| **M2** | Number detector | Read the color and number on it |
| **M3** | Motion-blur fine-tune | Keep reading when the plate spins past |

All three are YOLO detectors trained with Ultralytics. M3 continues from M2 with synthetic motion blur added to the training images.

## See it

<table>
  <tr>
    <td width="50%"><img src="runs/detect/m1_armor/val_batch0_pred.jpg" alt="M1 armor detections"><br><sub><b>M1.</b> Armor plates found on held-out frames</sub></td>
    <td width="50%"><img src="assets/training.png" alt="Training progress for the three models"><br><sub><b>Training.</b> Accuracy climbing per epoch, all three models</sub></td>
  </tr>
</table>

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install ultralytics opencv-python pyyaml

python scripts/m1_detect.py clip.mp4                  # or a camera index, or: screen
```

## Go deeper

[Full technical README](DETAILS.md)

Part of [HEAT Robotics](https://github.com/karamh5).
