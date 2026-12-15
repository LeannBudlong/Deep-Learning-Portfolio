---
title: Sign Speak
---

# Sign Speak

### A Deep Learning-Based Filipino Sign Language Recognition System Through Spatial and Temporal Gesture Analysis

## Project Overview

Sign Speak is a deep learning case study that explores the recognition of isolated Filipino Sign Language (FSL) gestures through different spatial and temporal feature representations. The project investigates how different deep learning architectures process visual information and hand movements to recognize signs.

Using the FSL-105 dataset, which contains 2,130 video clips representing 105 isolated Filipino Sign Language classes, the study implements and evaluates three deep learning architectures: CNN, CNN-LSTM, and Landmark-GRU.

Rather than focusing solely on classification accuracy, the study examines the contribution of temporal information, robustness under varying recording conditions, and computational efficiency.

## Project Objectives

- Develop deep learning models for isolated Filipino Sign Language recognition.
- Investigate the contribution of spatial and temporal information to gesture recognition.
- Compare image-based and hand landmark-based recognition approaches.
- Evaluate model performance, robustness, and computational efficiency.
- Identify the strengths, limitations, and practical trade-offs of each architecture.

## Model Architectures

| Model | Recognition Approach |
|---|---|
| CNN | Spatial feature extraction using MobileNetV3-Small |
| CNN-LSTM | Spatial and temporal feature learning |
| Landmark-GRU | Hand landmark-based temporal feature learning |

## Project Development Phases

The development of Sign Speak is documented through four phases. Each phase presents the activities accomplished, technical decisions, challenges encountered, and findings obtained throughout the project.

### [Phase 1 — Project Planning](./signspeak/phase01.md)

Problem identification, project conceptualization, literature review, research objectives, and proposed methodology.

### [Phase 2 — Data Collection and Preparation](./signspeak/phase02.md)

Dataset acquisition, exploratory data analysis, data quality assessment, preprocessing, and feature extraction.

### [Phase 3 — Model Design and Initial Experiments](./signspeak/phase03.md)

Model architecture development, training configurations, implementation, and initial experimental results.

### [Phase 4 — Model Evaluation and Analysis](./signspeak/phase04.md)

Hyperparameter tuning, experimental evaluation, comparative analysis, interpretation of results, and project limitations.

## Implementation and Source Code

The complete Jupyter Notebook contains the implementation, training procedures, experimental results, visualizations, and corresponding interpretations.

[View the Complete Implementation](./signspeak/SignSpeak_FSL_Recognition.ipynb)

## Technologies Used

- Python
- PyTorch
- Torchvision
- MediaPipe
- OpenCV
- Scikit-learn
- NumPy
- Pandas
- Matplotlib

## Project Members

**Group 1**

- Alex Ablanque Jr.
- Leann Joy Budlong
- Eumir Maling
- Kathryn Leigh Martinito
- Andrea Keavy Ocay
- Kent Ormillada

## Dataset Attribution

Tupal, I. J. (2023). *FSL-105: A dataset for recognizing 105 Filipino sign language videos* (Version 2) [Data set]. Mendeley Data. https://doi.org/10.17632/48y2y99mb9.2

---

*Developed as part of our Deep Learning course requirements, December 2026.*
