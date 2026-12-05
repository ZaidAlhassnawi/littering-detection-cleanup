# Experiment 01 — Setup Guide

## Prerequisites
- Windows.
- Python 3.13 (the experiment used 3.13.2).
- Run all commands from the repository root.

## 1. Create the virtual environment
py -3.13 -m venv .venv

## 2. Upgrade pip
.\.venv\Scripts\python.exe -m pip install --upgrade pip

## 3. Install the tested CPU packages
.\.venv\Scripts\python.exe -m pip install torch==2.15.0+cpu torchvision==0.29.2+cpu --index-url https://download.pytorch.org/whl/cpu

## 4. Install the remaining recorded dependencies
.\.venv\Scripts\python.exe -m pip install -r experiments\exp_01\requirements-cpu.txt

## 5. Verify installation
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -c "import torch, cv2, ultralytics; print(torch.__version__, cv2.__version__, ultralytics.__version__)"

## Main libraries
- PyTorch: runs the neural network.
- Torchvision: provides computer-vision components used by the detector.
- Ultralytics: loads and runs YOLO models.
- OpenCV: reads and writes images and videos.

requirements-cpu.txt records the complete installed dependency versions.
RESULTS.md records the first experiment and its limitations.

The virtual environment, videos, and model weights are kept locally.
The sample video must be downloaded separately from the source in RESULTS.md.
The first detection run downloads the model weights if they are missing.
