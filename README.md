
# Human Motion Recognition Using Deep Neural Networks

## Overview
This project focuses on human activity recognition (HAR) from video data using deep learning models.  
The goal is to classify human actions by capturing both spatial features (body posture) and temporal dynamics (motion over time).

Multiple neural network architectures were implemented and evaluated to understand how model design influences performance in video-based classification tasks.

---

## Problem Statement
Human Activity Recognition (HAR) is a challenging computer vision problem that requires models to understand both appearance and motion.  

In this project, the task is formulated as a multi-class classification problem, where each input video is classified into one of several predefined activity categories.

---

## Dataset
The project uses the **Human Activity Recognition Video Dataset** from Kaggle:  
https://www.kaggle.com/datasets/sharjeelmazhar/human-activity-recognition-video-dataset  

- Input: video clips  
- Processing: converted into sequences of image frames  
- Each sample represents a sequence over time  

---

## Approach

### 🔹 Data Processing
- Extracted frames from video sequences  
- Normalized and structured frame data  
- Prepared temporal input for model training  
- Several data augmentation strategies added

---

### 🔹 Model Architectures

| Model | Description | Parameters |
|------|------------|------------|
| Baseline MLP | Simple fully connected neural network | ~1.5 Million |
| Improved MLP | Deeper MLP with higher capacity | ~63.0 Million |
| 3D ConvNet | Captures spatiotemporal features across frames | ~21.6 Million |

---

### 🔹 Training & Evaluation
- Trained multiple models on the dataset  
- Compared performance across architectures  
- Evaluated trade-offs between model complexity and representation capability  

---

## Model Comparison

- **Baseline MLP (~1.5M params)**  
  - Faster training  
  - Limited ability to capture temporal information  

- **Improved MLP (~63M params)**  
  - Higher capacity  
  - Better representation but computationally expensive  

- **3D ConvNet (~21.6M params)**  
  - Designed for video data  
  - Captures spatial + temporal patterns  
  - Most suitable for motion recognition  

---

## Key Insights

- Model architecture plays a critical role in performance for video-based tasks  
- 3D ConvNet significantly improves motion understanding by leveraging temporal features  
- Increasing model size does not always guarantee optimal performance  
- There is a clear trade-off between accuracy and computational cost  

---

## Implementation

A Jupyter Notebook implementation is provided for demonstration purposes.

The notebook focuses on:
- Model experimentation  
- Performance comparison  
- Understanding deep learning behavior on spatiotemporal data  

The goal of this project is to demonstrate applied deep learning concepts rather than production deployment.

---

## Tools & Technologies

- Python  
- PyTorch 
- torchvision
- NumPy  
- OpenCV 
- matplotlib
- tqdm
- seaborn
- sklearn

---

## Value of the Project

This project demonstrates:

- Application of deep learning to real-world computer vision problems  
- Understanding of spatiotemporal modeling  
- Model comparison and performance analysis  
- Transition from experimentation to practical AI insight generation  

---

## Key Findings

- The **3D ConvNet achieved the best performance**, confirming its strength in modeling temporal dependencies in video data  
- Increasing model complexity improves performance, but does not scale linearly with parameter size  
- Pure MLP architectures struggle with motion-heavy tasks due to lack of temporal feature extraction  
- There is a clear trade-off between **model performance and computational cost**  

This comparison demonstrates the importance of architecture selection in real-world deep learning applications.

---

## Future Improvements

- Apply transfer learning for improved performance  
- Optimize models for real-time inference  
- Deploy as a real-time human activity recognition system  


