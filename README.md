# Project 2.2: Small-Object Detection
### YOLOv8 vs. RT-DETR | SAHI Sliced Inference | INT8 ONNX Quantization

## Overview

This project focuses on improving small-object detection in industrial safety environments, specifically detecting workers wearing or not wearing safety helmets in construction-site CCTV footage.

The project explores YOLOv8 and RT-DETR object detection architectures, SAHI (Slicing Aided Hyper Inference) for detecting small objects, and INT8 ONNX quantization for efficient edge deployment.

The objective is to improve detection performance for distant workers while reducing model size and inference latency.

## Project Links

- **Google Colab Notebook:** [Open Project 2.2 in Google Colab](https://colab.research.google.com/drive/1vmUw5RAE7gxfFAypGLBZ-HjYMRPLHn-L?usp=sharing)
- **GitHub Repository:** [Project 2.2 Repository](https://github.com/naghulpranav001/Project_2.2_Small_Object_Detection_YOLOv8_RT_DETR_SAHI_INT8_ONNX_Quantization)

## Objectives

- Analyze the Safety Helmet Wearing Dataset.
- Convert Pascal VOC XML annotations into YOLO format.
- Train and evaluate YOLOv8 object detection models.
- Investigate small-object detection performance.
- Implement SAHI sliced inference.
- Export trained models to ONNX format.
- Apply INT8 quantization to reduce model size and inference latency.
- Benchmark ONNX FP32 and INT8 models.
- Explore RT-DETR for object detection comparison.

## Dataset

**Safety Helmet Wearing Dataset**

| Dataset Property | Value |
|---|---:|
| Total Images | 5,000 |
| Total XML Annotations | 5,000 |
| Total Object Annotations | 75,578 |

### Dataset Split

| Split | Images |
|---|---:|
| Training | 3,500 |
| Validation | 1,000 |
| Testing | 500 |
| **Total** | **5,000** |

The dataset is not included in this repository. Please obtain the dataset separately and configure the dataset paths before running the notebooks.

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
- OpenCV
- Matplotlib

## Project Implementation

### Day 1 — Dataset Initialization and Understanding

- Dataset inspection and analysis
- Pascal VOC XML annotation analysis
- XML to YOLO annotation conversion
- Dataset splitting and configuration
- Bounding-box and class-distribution analysis

### Day 2 — YOLOv8 Baseline Training

- Pretrained YOLOv8 model setup
- Baseline model training
- Validation and test evaluation
- Training curves and confusion-matrix visualization
- Prediction visualization

### Day 3 — SAHI Small-Object Detection

- Small-object size analysis
- SAHI sliced inference implementation
- Slice configuration tuning
- Baseline YOLO vs. SAHI comparison
- Full test-set evaluation

### Day 4 — ONNX Export and INT8 Quantization

- ONNX model export
- INT8 quantization and calibration
- ONNX inference benchmarking
- Model size and latency comparison
- RT-DETR baseline exploration and comparison
- Final evaluation and result analysis

## ONNX Benchmark Results

CPU benchmark performed using 100 images.

| Model | Average Latency | FPS | Model Size |
|---|---:|---:|---:|
| FP32 ONNX | 55.96 ms | 17.87 | 12.16 MB |
| INT8 ONNX | 40.80 ms | 24.51 | 3.48 MB |
| Calibrated INT8 ONNX | 40.76 ms | 24.53 | 3.48 MB |

### Benchmark Observations

- INT8 quantization reduced the ONNX model size from 12.16 MB to 3.48 MB.
- Calibrated INT8 achieved an average latency of 40.76 ms.
- The calibrated INT8 model achieved 24.53 FPS in the measured CPU benchmark.
- Quantization improved inference speed and reduced model size in the tested environment.

## Repository Structure

```text
Project-2.2/
├── notebooks/
│   ├── 01_dataset_understanding_and_eda.ipynb
│   ├── 02_yolov8_baseline_training.ipynb
│   ├── 03_sahi_small_object_detection.ipynb
│   └── 04_onnx_quantization_benchmark.ipynb
├── results/
│   ├── day1/
│   ├── day2/
│   ├── day3/
│   └── day4/
├── .gitignore
└── README.md
```

The `results/` directory contains experiment outputs, evaluation metrics, plots, and visualizations.

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/naghulpranav001/Project_2.2_Small_Object_Detection_YOLOv8_RT_DETR_SAHI_INT8_ONNX_Quantization.git
   ```

2. Navigate to the project directory.

3. Install the required dependencies.

4. Obtain the Safety Helmet Wearing Dataset separately.

5. Configure the dataset paths.

6. Open the notebooks using Jupyter Notebook or Google Colab.

7. Execute the notebooks in the appropriate order.

**Google Colab:** [Open the Project Notebook](https://colab.research.google.com/drive/1vmUw5RAE7gxfFAypGLBZ-HjYMRPLHn-L?usp=sharing)

## Author

**Naghul Pranav**

Computer Science Engineering

## Project Focus

Industrial Safety | Small-Object Detection | Computer Vision | Edge AI | Model Optimization