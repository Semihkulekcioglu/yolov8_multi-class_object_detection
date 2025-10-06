[English](README.md) | [Türkçe](README.tr.md)

# YOLOv8 Object Detection Project

This project is a Python application that performs real-time object detection using the YOLOv8 model. It is developed using OpenCV and ONNX Runtime.

## Features

- Object detection from image and video files
- Real-time object detection through webcam
- YOLOv8n model support trained on COCO dataset
- Customizable confidence threshold
- Class label and confidence score display for detected objects

## Requirements

```bash
pip install -r requirements.txt
```

## Usage

The program can be run with the following parameters:

```bash
python detection.py --source [SOURCE] --names [CLASS_NAMES] --model [MODEL] --tresh [THRESHOLD] --thickness [LINE_THICKNESS]
```

### Parameters

- `--source`: Image/video file path or "0" for webcam (default: "data/videos/road.mp4")
- `--names`: File containing class names (default: "data/class.names")
- `--model`: ONNX model file (default: "yolov8n.onnx")
- `--tresh`: Confidence threshold (default: 0.25)
- `--thickness`: Bounding box line thickness (default: 2)

### Example Usage

```bash
# Using with video file
python detection.py --source data/videos/road.mp4

# Using with webcam
python detection.py --source 0

# Using with image file
python detection.py --source data/images/horses.jpg
```

## Project Structure

```
├── data/
│   ├── class.names        # COCO dataset class names
│   ├── images/           # Example image files
│   └── videos/           # Example video files
├── detection.py          # Main program
├── requirements.txt      # Required Python packages
└── yolov8n.onnx         # YOLOv8 nano model
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.