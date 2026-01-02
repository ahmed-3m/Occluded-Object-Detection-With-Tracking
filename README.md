# Occluded-object-detection-with-tracking

A project from a computer vision course that focuses on detecting and tracking occluded objects in video sequences.

## Requirements

    Python 3
    OpenCV
    NumPy

## Quick start

1. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\\Scripts\\activate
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

## Usage

Clone the repository to your local machine and run the following command:

python testing.py

## Results

The program outputs a video with the occluded objects marked with bounding boxes and their tracking trajectory.

## Notes

The project uses a combination of object detection and object tracking algorithms to achieve its results. The object detection is done using YOLOv3 classifier, while the object tracking is done using the centroid algorithm.

This is just a basic implementation and can be improved by using more advanced object detection and tracking algorithms for better results.
