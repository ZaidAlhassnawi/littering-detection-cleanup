# Experiment 01 — Initial Video Detection Test

## Purpose
Verify that the environment can load a pretrained model, process a video,
and save detection results.

## Environment
- Python: 3.13.2
- PyTorch: 2.15.0+cpu
- Ultralytics: 8.4.227
- OpenCV: 5.1.0
- Processor: Intel Core i7-12700K
- Device: CPU

## Input and model
- Video: OpenCV vtest.avi
- Source: https://raw.githubusercontent.com/opencv/opencv/4.x/samples/data/vtest.avi
- Model: YOLO11n (pretrained)
- Requested image size: 416
- Actual inference shape: 320 x 416

## Command
Run from the repository root:
.venv\Scripts\yolo.exe detect predict model=models/yolo11n.pt source=data/raw/exp_01/vtest.avi device=cpu imgsz=416 save=True project=outputs/exp_01 name=smoke_test

## Observed results
- Processed 795 of 795 frames.
- Average preprocessing: 0.6 ms/frame.
- Average inference: 10.9 ms/frame.
- Average postprocessing: 0.4 ms/frame.
- Reported output: runs/detect/outputs/exp_01/smoke_test
- Output playback verified manually; bounding boxes observed on people.

## Limitations
This test verifies initial operation only.
It does not evaluate bottle/cup detection, tracking, or littering events.
The timings exclude full video reading and saving time.
Performance on the target demonstration laptop remains untested.

