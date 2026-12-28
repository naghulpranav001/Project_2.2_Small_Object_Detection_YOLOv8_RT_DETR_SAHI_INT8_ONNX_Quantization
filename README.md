# Project 2.2: Small-Object Detection using YOLOv8 and RT-DETR, SAHI Sliced Inference & INT8 ONNX Quantization

## 📌 Project Overview

This project focuses on developing and evaluating a deep learning-based object detection system for industrial safety monitoring.

The system is designed to detect workers and helmet-related objects in high-resolution construction-site CCTV images. It addresses the challenges of detecting distant workers and small objects while maintaining efficient inference performance on resource-constrained systems.

The project combines **YOLOv8, RT-DETR, SAHI (Slicing Aided Hyper Inference), ONNX Runtime, and INT8 quantization** to investigate the trade-off between detection accuracy, inference speed, and model size.

### 🔗 Project Links

- **GitHub Repository:** [Project 2.2 GitHub](https://github.com/naghulpranav001/Project_2.2_Small_Object_Detection_YOLOv8_RT_DETR_SAHI_INT8_ONNX_Quantization)
- **Google Colab Notebook:** [Open Project Implementation in Google Colab](https://colab.research.google.com/drive/1vmUw5RAE7gxfFAypGLBZ-HjYMRPLHn-L?usp=sharing)

---

## 🎯 Objectives

- Develop an object detection model using YOLOv8.
- Explore RT-DETR as a transformer-based object detection model.
- Analyze the impact of small objects on detection performance.
- Implement SAHI sliced inference to improve small-object detection.
- Export trained models to ONNX format.
- Apply INT8 quantization to reduce model size and inference latency.
- Benchmark FP32 and INT8 ONNX models.
- Compare detection accuracy, speed, and model size.
- Investigate the suitability of object detection models for edge deployment in industrial safety applications.

---

## 🏭 Problem Statement

Industrial safety systems often use wide-angle, high-resolution CCTV cameras to monitor construction sites.

However, conventional object detection models face two major challenges:

### 1. Small-Object Detection

Distant workers and helmets may occupy fewer than 20 × 20 pixels in a 1920 × 1080 image.

When the image is resized to a smaller model input resolution, important visual features may be lost, resulting in missed detections.

### 2. Edge-Device Deployment

Industrial monitoring systems require efficient inference with limited computational resources.

Large detection models may introduce high latency and memory requirements, making model optimization necessary.

### Proposed Solution

The project investigates the use of YOLOv8 and RT-DETR for object detection, SAHI for sliced inference, and ONNX INT8 quantization for efficient model execution.

---

## 📂 Dataset

**Dataset:** Safety Helmet Wearing Dataset

| Dataset Attribute | Details |
|---|---|
| Total Images | 5,000 |
| Image Format | PNG |
| Annotation Format | XML |
| Total Object Annotations | 75,578 |
| Training Images | 3,500 |
| Validation Images | 1,000 |
| Testing Images | 500 |
| Number of Classes | 7 |

### Dataset Classes

| Class ID | Class Name |
|---|---|
| 0 | helmet |
| 1 | head_with_helmet |
| 2 | person_with_helmet |
| 3 | face |
| 4 | head |
| 5 | person_no_helmet |
| 6 | person |

### Dataset Preparation

The dataset preparation process involved:

1. Inspecting the images and XML annotations.
2. Parsing XML files to extract object bounding boxes and class labels.
3. Converting XML bounding boxes into YOLO annotation format.
4. Normalizing bounding box coordinates.
5. Mapping object categories to class IDs.
6. Splitting the dataset into training, validation, and testing sets.
7. Creating the YOLO dataset configuration YAML file.

The dataset itself is excluded from the GitHub repository to avoid uploading large dataset files.

---

## 📓 Google Colab Notebook — Implementation Details

The Google Colab notebook contains the cloud-based project implementation and experiments.

### 1. Environment Setup

- Install and configure the required Python libraries.
- Set up the deep learning environment.
- Verify the availability of the runtime device.

### 2. Dataset Preparation

- Load the Safety Helmet Wearing Dataset.
- Process the image annotations.
- Convert XML annotations into YOLO format.
- Prepare the dataset splits and configuration.

### 3. YOLOv8 Model Implementation

- Load the YOLOv8 model.
- Configure the model for seven object classes.
- Set training parameters such as image size, batch size, and epochs.
- Train and evaluate the baseline detection model.

### 4. Small-Object Analysis

- Analyze the dimensions of annotated objects.
- Identify small objects using the threshold of 20 × 20 pixels.
- Calculate the percentage of small objects in the dataset.
- Investigate the challenges associated with detecting distant workers.

### 5. SAHI Sliced Inference

- Integrate SAHI with the YOLOv8 detection model.
- Divide images into overlapping slices.
- Perform object detection on individual slices.
- Merge the resulting detections.
- Evaluate the impact of sliced inference on detection performance.

### 6. ONNX Model Export

- Export the trained detection model to ONNX format.
- Verify the exported model.
- Prepare the model for ONNX Runtime inference.

### 7. INT8 Quantization

- Prepare calibration images.
- Apply INT8 quantization to the ONNX model.
- Generate quantized ONNX model files.
- Compare the quantized model with the FP32 model.

### 8. ONNX Performance Benchmarking

- Benchmark FP32 ONNX inference.
- Benchmark INT8 ONNX inference.
- Measure average latency and FPS.
- Compare model sizes.
- Analyze the performance improvements obtained through quantization.

### 9. RT-DETR Experiments

- Load the RT-DETR-L model.
- Configure the model for the custom dataset.
- Perform baseline training experiments.
- Investigate transformer-based object detection performance.

### 10. Results and Visualization

- Generate detection performance metrics.
- Analyze model performance.
- Inspect generated plots and evaluation outputs.
- Compare the approaches investigated in the project.

**Note:** The Google Colab notebook is the implementation resource. The GitHub repository contains the project notebooks, documentation, and selected results and artifacts.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| PyTorch | Deep learning framework |
| Ultralytics YOLOv8 | Object detection |
| RT-DETR | Transformer-based object detection |
| SAHI | Sliced inference for small objects |
| ONNX | Model interoperability and export |
| ONNX Runtime | ONNX inference and benchmarking |
| INT8 Quantization | Model optimization |
| OpenCV | Image processing and visualization |
| Jupyter Notebook | Local development and experiments |
| Google Colab | Cloud-based implementation |
| Git & GitHub | Version control and project hosting |

---

## 📊 Results

### ONNX Runtime Benchmark

The following benchmark was conducted using 100 images on the CPU with ONNX Runtime.

| Model | Average Latency | Median Latency | FPS | Model Size |
|---|---:|---:|---:|---:|
| FP32 ONNX | 55.96 ms | 55.80 ms | 17.87 | 12.16 MB |
| Original INT8 ONNX | 40.80 ms | 41.00 ms | 24.51 | 3.48 MB |
| Calibrated INT8 ONNX | 40.76 ms | 40.74 ms | 24.53 | 3.48 MB |

### Quantization Performance Improvement

Compared with the FP32 ONNX model, the calibrated INT8 model achieved:

- **Approximately 27.2% lower average inference latency**
- **Approximately 37.3% smaller model size**
- **Approximately 37.3% higher inference throughput**

These results demonstrate the potential of INT8 quantization to improve inference efficiency.

### Small-Object Analysis

| Metric | Result |
|---|---:|
| Total Annotated Objects | 75,578 |
| Small Objects (<20 × 20 pixels) | 21,165 |
| Percentage of Small Objects | 28.00% |

### Baseline YOLOv8 Detection Evaluation

| Metric | Result |
|---|---:|
| True Positives (TP) | 701 |
| False Positives (FP) | 129 |
| False Negatives (FN) | 152 |
| Precision | 0.8446 |
| Recall | 0.8218 |
| F1 Score | 0.8330 |

These metrics were obtained from the recorded baseline evaluation sample.

---

## 📁 Repository Structure

```text
Project_2.2_Small_Object_Detection_YOLOv8_RT_DETR_SAHI_INT8_ONNX_Quantization/
│
├── notebooks/
│   ├── Day 1 - Dataset Preparation
│   ├── Day 2 - YOLOv8 Baseline Training
│   ├── Day 3 - SAHI Small-Object Detection
│   └── Day 4 - ONNX Quantization and RT-DETR
│
├── results/
│   ├── day1/
│   ├── day2/
│   ├── day3/
│   └── day4/
│
├── README.md
├── .gitignore
└── Google Colab Notebook
```

*The directory structure above provides a logical overview. Refer to the actual repository files for the exact filenames and folder organization.*

---

## 🚀 How to Access the Project

### Google Colab

1. Open the [Google Colab Notebook](https://colab.research.google.com/drive/1vmUw5RAE7gxfFAypGLBZ-HjYMRPLHn-L?usp=sharing).
2. Review the notebook cells and implementation.
3. Connect to a runtime.
4. Execute the implementation cells in sequence.
5. Ensure the required dataset and model files are available before running training or evaluation.

### GitHub

1. Clone the repository:

```bash
git clone https://github.com/naghulpranav001/Project_2.2_Small_Object_Detection_YOLOv8_RT_DETR_SAHI_INT8_ONNX_Quantization.git
```

2. Navigate to the project directory:

```bash
cd Project_2.2_Small_Object_Detection_YOLOv8_RT_DETR_SAHI_INT8_ONNX_Quantization
```

3. Install the required dependencies according to the notebook environment.

4. Open the notebooks using Jupyter Notebook or JupyterLab.

---

## 🔍 Key Learnings

- Object detection model training and evaluation.
- XML-to-YOLO annotation conversion.
- Bounding box normalization and class mapping.
- Small-object detection challenges.
- SAHI sliced inference.
- YOLOv8 and RT-DETR model experimentation.
- ONNX model export.
- INT8 quantization and calibration.
- Inference latency and FPS benchmarking.
- Model optimization for edge deployment.

---

## 🔮 Future Improvements

- Train larger YOLOv8 model variants using GPU acceleration.
- Perform more extensive YOLOv8 vs RT-DETR comparisons.
- Evaluate SAHI with additional slice sizes and overlap configurations.
- Investigate FP16 and other model optimization approaches.
- Test optimized models on edge hardware.
- Evaluate real-time detection on CCTV video streams.
- Improve detection performance for distant workers and small helmets.

---

## 👨‍💻 Author

**Naghul Pranav**

Computer Science Engineering

### Areas of Interest

- Artificial Intelligence
- Deep Learning
- Computer Vision
- Object Detection
- Model Optimization
- Edge AI

---

## 📌 Project Status

This project investigates small-object detection, sliced inference, and model optimization through YOLOv8 and RT-DETR experiments.

The implementation includes dataset preparation, baseline detection, SAHI analysis, ONNX export, INT8 quantization, and CPU benchmarking.

The project is intended as a practical exploration of efficient object detection for industrial safety monitoring.
