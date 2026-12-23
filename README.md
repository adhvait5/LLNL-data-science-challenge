# LLNL-data-science-challenge

# Amodal Object Reconstruction Using Deep Learning

**Lawrence Livermore National Laboratory (LLNL) | Data Science Challenge 2025**

## Overview

This research project was conducted during the 2025 Data Science Challenge at Lawrence Livermore National Laboratory (LLNL). The objective was to develop deep learning models capable of reconstructing partially occluded objects from video sequences by leveraging spatial and temporal information.

Unlike traditional image segmentation, amodal segmentation aims to predict the complete structure of an object, including regions that are not directly visible.

## Research Objectives

- Reconstruct occluded object regions using deep learning.
- Leverage temporal information across consecutive video frames.
- Investigate and compare spatial and spatiotemporal neural network architectures.
- Improve reconstruction accuracy while reducing computational overhead.
- Evaluate model performance using quantitative computer vision metrics.

## Model Architectures

| Architecture | Approach |
|---|---|
| U-Net with ResNet-34 | Spatial feature extraction and segmentation |
| 3D CNN | Spatiotemporal feature extraction |
| VideoAmodalNet | ResNet-based feature extraction with temporal convolutions |
| Conv-BiLSTM U-Net | Bidirectional temporal modeling and spatial reconstruction |

## Methodology

1. **Data Preprocessing:** Prepare video sequences and corresponding segmentation masks for model training.
2. **Feature Extraction:** Extract spatial and temporal representations from video frames.
3. **Model Development:** Implement and experiment with multiple deep learning architectures.
4. **Training and Optimization:** Optimize model parameters and evaluate computational efficiency.
5. **Performance Evaluation:** Compare reconstruction quality and inference performance across architectures.


Model performance was evaluated using:

- Intersection over Union (IoU)
- Dice coefficient
- Pixel accuracy
- Peak Signal-to-Noise Ratio (PSNR)
- Inference latency

## Technologies

- Python
- PyTorch
- NumPy
- Computer Vision
- Convolutional Neural Networks
- Recurrent Neural Networks
- Spatiotemporal Deep Learning

## Research Poster

The research poster provides additional details regarding the problem formulation, experimental methodology, model architectures, and quantitative results. The poster is available on my LinkedIn profile under experience. (https://www.linkedin.com/in/adhvaitpurayil05/)

## Applications

Amodal object reconstruction has potential applications in:

- Autonomous driving and perception systems
- Robotics and autonomous navigation
- Video understanding
- Object tracking
- Scene reconstruction

## Acknowledgments

This project was completed as part of the 2025 Data Science Challenge at Lawrence Livermore National Laboratory.

I would like to acknowledge the researchers, mentors, organizers, and fellow participants who contributed to this collaborative research experience.

## Repository Scope

This repository serves as a research portfolio documenting the project. Original datasets, source code, and internal research materials are not distributed through this repository.

## Author

**Adhvait Purayil**

- M.S. Data Science — University of California, Irvine
- B.S. Data Science — University of California, Riverside
- [GitHub](https://github.com/adhvait5)
