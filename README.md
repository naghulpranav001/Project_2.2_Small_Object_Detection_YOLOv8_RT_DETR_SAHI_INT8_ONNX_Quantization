# Project 2.2: Small-Object Detection (YOLOv8 vs. RT-DETR), Sliced Inference (SAHI) & INT8 ONNX Quantization

## Overview

This project focuses on improving small-object detection in industrial safety environments, specifically detecting workers wearing or not wearing safety helmets in construction-site CCTV footage.

The project explores YOLOv8 and RT-DETR object detection architectures, SAHI sliced inference for small-object detection, and INT8 ONNX quantization for efficient edge deployment.

## Objectives

- Understand and analyze the Safety Helmet Wearing Dataset.
- Convert Pascal VOC XML annotations into YOLO format.
- Train and evaluate YOLOv8 object detection models.
- Investigate small-object detection performance.
- Implement SAHI sliced inference.
- Export trained models to ONNX format.
- Apply INT8 quantization to reduce model size and inference latency.
- Benchmark ONNX FP32 and INT8 models.
- Explore RT-DETR for object detection comparison.

## Dataset

Safety Helmet Wearing Dataset

- Total images: 5,000
- Total XML annotations: 5,000
- Total object annotations: 75,578

### Dataset Split

| Split | Images |
|---|---:|
| Training | 3,500 |
| Validation | 1,000 |
| Testing | 500 |

The dataset is not included in this repository. Please obtain the dataset separately.

## Technologies Used

- Python
- PyTorch
- Ultralytics YOLOv8
- RT-DETR
- SAHI
- ONNX
- ONNX Runtime
- Jupyter Notebook
- Google Colab
- Matplotlib
- OpenCV

## Project Implementation

### Day 1: Dataset Initialization and Understanding
- Dataset inspection
- XML annotation analysis
- XML to YOLO annotation conversion
- Dataset splitting and configuration

### Day 2: YOLOv8 Baseline Training
- Pretrained YOLOv8 model setup
- Baseline model training
- Evaluation and visualization

### Day 3: SAHI Small-Object Detection
- Small-object analysis
- Sliced inference implementation
- SAHI configuration tuning
- YOLO vs. SAHI evaluation

### Day 4: ONNX Export and INT8 Quantization
- ONNX model export
- INT8 quantization
- Inference latency benchmarking
- Model size comparison
- RT-DETR baseline exploration

## ONNX Benchmark Results

CPU benchmark using 100 images:

| Model | Average Latency | FPS | Model Size |
|---|---:|---:|---:|
| FP32 ONNX | 55.96 ms | 17.87 | 12.16 MB |
| INT8 ONNX | 40.80 ms | 24.51 | 3.48 MB |
| Calibrated INT8 ONNX | 40.76 ms | 24.53 | 3.48 MB |

INT8 quantization reduced model size and improved inference speed in the measured CPU benchmark.

## Repository Structure

```text
Project-2.2/
+-- notebooks/
¦   +-- 01_dataset_understanding_and_eda.ipynb
¦   +-- 02_yolov8_baseline_training.ipynb
¦   +-- 03_sahi_small_object_detection.ipynb
¦   +-- 04_onnx_quantization_benchmark.ipynb
+-- .gitignore
+-- README.md
```

## How to Run

1. Clone this repository.
2. Install the required dependencies.
3. Obtain the dataset separately.
4. Configure the dataset paths.
5. Open the notebooks using Jupyter Notebook or Google Colab.
6. Execute the notebooks in the appropriate order.

## Author

Naghul Pranav

Computer Science Engineering

## Project Focus

Industrial Safety | Small-Object Detection | Computer Vision | Edge AI | Model Optimization
