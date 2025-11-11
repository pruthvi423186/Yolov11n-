# License Plate Detection using YOLO11

This project implements a custom-trained YOLO11 model for license plate detection and recognition. The model was trained on 10,000 images from a custom dataset to accurately detect license plates in images and videos.

## 📋 Table of Contents
- [Model Training](#model-training)
- [Installation](#installation)
- [Inference](#inference)
  - [Image Inference](#image-inference)
  - [Video Inference](#video-inference)
- [Training Metrics](#training-metrics)
- [Model Details](#model-details)
- [Project Resources](#project-resources)

## 🚀 Model Training

The model was trained using YOLO11n as the base architecture with the following configuration:

```python
from ultralytics import YOLO

# Load a model
model = YOLO("yolo11n.pt")

# Train the model
results = model.train(
    data="D:\yolo\License Plate Recognition.v11i.yolov11\data.yaml",
    project="Park",
    batch=16,
    save_period=1,
    save_json=True,
    epochs=100,
    device=0,
)
```

### Training Parameters:
- **Dataset**: 10,000 custom images
- **Base Model**: YOLO11n
- **Epochs**: 100
- **Batch Size**: 16
- **Device**: GPU (device=0)
- **Model Output**: `Park.pt`

### Training Monitoring:
Training was monitored and validated using Comet ML. You can view the complete training metrics and visualizations [here](https://www.comet.com/pruthvi423186/training/0e9f977495cd414c8d084c98cd914c09?experiment-tab=panels&prevPath=).

## 📦 Installation

Before running inference, install the required dependencies:

```bash
# Install Ultralytics
pip install ultralytics

# Optional: Install additional dependencies for video processing
pip install opencv-python
```

## 🔍 Inference

### Image Inference

Run inference on a single image and save the output:

```python
from ultralytics import YOLO

# Load the trained model
model = YOLO("Park.pt")

# Define path to the image file
source = "path/to/image.jpg"

# Run inference and save results
results = model(source, save=True, project="predictions", name="images")

# Results will be saved in: predictions/images/
```

### Video Inference

Run inference on a video file and save the output:

```python
from ultralytics import YOLO

# Load the trained model
model = YOLO("Park.pt")

# Define path to the video file
source = "path/to/video.mp4"

# Run inference and save results
results = model(source, save=True, project="predictions", name="videos")

# Results will be saved in: predictions/videos/
```

### Output Location

- **Images**: Results are saved in `predictions/images/` directory
- **Videos**: Results are saved in `predictions/videos/` directory

The output will include:
- Annotated images/videos with bounding boxes
- Detection confidence scores
- Labeled license plates

## 📊 Training Metrics

The model was trained for 100 epochs with continuous monitoring via Comet ML. Key metrics include:
- Training loss convergence
- Validation accuracy
- Precision and Recall metrics
- mAP (mean Average Precision) scores

View detailed training metrics: [Comet ML Dashboard](https://www.comet.com/pruthvi423186/training/0e9f977495cd414c8d084c98cd914c09?experiment-tab=panels&prevPath=)

## 🎯 Model Details

- **Architecture**: YOLO11n (nano variant)
- **Task**: Object Detection (License Plates)
- **Training Dataset**: 10,000 images
- **Model Weight**: `Park.pt`
- **Framework**: Ultralytics YOLO11

## 📝 Usage Tips

1. Ensure the `Park.pt` model file is in your working directory
2. Replace `"path/to/image.jpg"` or `"path/to/video.mp4"` with your actual file paths
3. The model will automatically create output directories if they don't exist
4. For batch processing, you can pass a directory path as the source

## 🤝 Contributing

Feel free to open issues or submit pull requests for improvements.

## 🔗 Project Resources

### Roboflow Workspace
Access the complete dataset and project workspace:
- **Project Dashboard**: [Park Detection - Roboflow](https://app.roboflow.com/yolo-dzmhm/park-xkd8i/models)
- Explore dataset versions, annotations, and model variations

### Project Workflow
View the end-to-end workflow implementation:
- **Workflow Visualization**: [Project Workflow](https://app.roboflow.com/workflows/embed/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ3b3JrZmxvd0lkIjoiV0JWQWtBeG00NXRMOHI0aGpnWGciLCJ3b3Jrc3BhY2VJZCI6Im1WMjYxQmxUT3pmeW5JcU5rcXNZNDRQR0pqQzMiLCJ1c2VySWQiOiJtVjI2MUJsVE96ZnluSXFOa3FzWTQ0UEdKakMzIiwiaWF0IjoxNzYyODU2NTk5fQ.mHh6veTNqiBI4txKVO2ttjMqxXrYOy6dvXO_vxE9aWM)
- Complete pipeline from data preprocessing to deployment

### Training Metrics
- **Comet ML Dashboard**: [Training Visualization](https://www.comet.com/pruthvi423186/training/0e9f977495cd414c8d084c98cd914c09?experiment-tab=panels&prevPath=)
- Real-time training metrics and performance analysis

## 📄 License

[Add your license information here]

---

**Note**: Make sure you have sufficient GPU memory if running inference on high-resolution videos.