# T06-A Reproduce Smoke Test

## 1. Device Specifications
- OS: Windows 11
- Processor: Intel
- RAM: 16GB
- Device: ASUS Vivobook

## 2. Environment & Libraries
- Python Version: 3.12
- **Libraries Check (pip check):** No broken requirements found.
- Setup Steps: Followed SETUP.md successfully.

## 3. Run Results
- Frames Processed: 795 frames
- Speed: 0.9ms preprocess, 20.6ms inference, 0.6ms postprocess per image
- Results Saved To: runs/detect/outputs/exp_01/smoke_test

## 4. Verification
- I watched the output video vtest.avi.
- Bounding boxes are correctly drawn around persons and vehicles.
- No errors or blockers were encountered.