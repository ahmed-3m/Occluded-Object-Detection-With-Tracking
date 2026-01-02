# Occluded-Object-Detection-With-Tracking

Detects and tracks occluded people in video sequences using YOLOv3 for detection and a centroid-based tracker for trajectories.

## Quick start

1. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

2. Install dependencies:

```bash
pip install opencv-python numpy
```

3. Ensure the required files are in place:
   - `yolov3_training_last.weights` and `yolov3_testing.cfg` in the repo root
   - A `data_target_tracking/` folder with input `.mp4` files

4. Run the demo:

```bash
python testing.py
```

## Project structure

```
.
├── testing.py         # Main detection + tracking pipeline
├── Preprocessing.py   # Dataset preprocessing utilities
├── masks_to_labels.py # Label conversion helpers
└── splitter.py        # Train/val split utility
```

## Results

The pipeline writes output videos with bounding boxes and tracked trajectories.

## Notes

- Requires YOLOv3 weights/config and input videos, which are not stored in this repo.
- The tracker is centroid-based and can drift under heavy occlusion.
