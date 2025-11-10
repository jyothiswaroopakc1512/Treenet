# TreeNet: Deep Learning Solution for Medicinal Plant Recognition

### Authors

**Jyothi Swaroopa (22BCE1677)**
**Gunnam Deekshitha (22BCE5018)**
**Guide:** Dr. R. Ashok Rajan

---

## Overview

**TreeNet** is a deep learning-based system designed to accurately recognize **medicinal plants** from images of different plant parts — such as leaves, flowers, fruits, stems, and bark.
Traditional plant identification systems mainly rely on leaf images, which limits accuracy in real-world conditions. TreeNet overcomes this limitation by using multi-organ recognition powered by **EfficientNet-B0** and **Generative Adversarial Networks (GANs)** for dataset augmentation.

The project bridges the gap between modern AI technology and traditional medicinal knowledge, assisting botanists, healthcare professionals, and researchers in identifying medicinal species quickly and reliably.

---

## Motivation

Medicinal plants are vital in drug discovery, herbal medicine, and biodiversity conservation. However, manual identification is:

* Slow and expert-dependent
* Difficult when only partial plant parts are visible
* Hard to scale for large datasets

TreeNet aims to automate this process through a robust, AI-driven approach that can recognize multiple plant parts under varying environmental conditions such as lighting, angles, and backgrounds.

---

## Key Features

| Module                              | Description                                                                                                                                                  |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1. Data Preprocessing Module**    | Loads, resizes (224×224), normalizes, and cleans images using MATLAB’s `imageDatastore`. Splits data (85% training, 15% validation) to ensure class balance. |
| **2. Model Training Module**        | Trains multiple deep learning models (EfficientNet-B0, ResNet50, Inception, GoogleNet, etc.) using transfer learning.                                        |
| **3. Model Evaluation & Selection** | Evaluates models using Accuracy, Precision, Recall, F1-score, and Confusion Matrix. EfficientNet-B0 achieved best results (≈71.55% validation accuracy).     |
| **4. Hyperparameter Optimization**  | Uses Bayesian Optimization and Grid Search to fine-tune parameters like learning rate, batch size, and dropout rate.                                         |
| **5. GAN-Based Image Generation**   | Uses a Generative Adversarial Network to generate synthetic plant part images to handle class imbalance and improve generalization.                          |
| **6. Final Model Integration**      | Integrates all modules with the optimized EfficientNet-B0 model for final training and deployment.                                                           |

---

## Algorithms Implemented

* **EfficientNet-B0:** Main CNN backbone with compound scaling and Swish activation for efficient deep learning.
* **Bayesian Optimization:** For automatic hyperparameter tuning.
* **Generative Adversarial Network (GAN):** For synthetic image generation and data augmentation.

---

## Implementation Details

* **Framework:** MATLAB (Deep Learning Toolbox)
* **Training Setup:**

  * Optimizer: Adam
  * Learning Rate: 3e-4
  * Batch Size: 16
  * Epochs: 30
  * Regularization: L2 = 1e-4
* **Training Device:** CPU-based (no GPU used)

---

## Results and Performance

| Metric                                | Score  |
| ------------------------------------- | ------ |
| Precision                             | 93.04% |
| Recall                                | 92.82% |
| F1-Score                              | 92.81% |
| Validation Accuracy (EfficientNet-B0) | 71.55% |

The model achieved high precision and recall, indicating reliable multi-part plant classification.
The confusion matrix showed consistent accuracy across categories (leaf, flower, fruit, bark, stem).

---

## Challenges and Solutions

| Challenge                                  | Solution                                                                          |
| ------------------------------------------ | --------------------------------------------------------------------------------- |
| Limited computational resources (CPU-only) | Used smaller image sizes and Bayesian Optimization to minimize training time.     |
| Large dataset with high memory usage       | Used MATLAB `imageDatastore` for efficient streaming.                             |
| Dataset imbalance                          | Trained a GAN to generate synthetic samples for underrepresented classes.         |
| Manual hyperparameter tuning               | Automated with Bayesian Optimization and Grid Search.                             |
| Complex model integration                  | Replaced final layers to match custom dataset and verified using smaller subsets. |

---

## Future Work

1. Integration of plant species classification to extend detection beyond parts to full species recognition.
2. Implementation of real-time recognition through mobile apps or drone-based monitoring.
3. Integration of explainable AI tools such as Grad-CAM or LIME to visualize decision regions.
4. Cloud-based training and deployment on platforms like AWS, GCP, or Azure.
5. Dataset expansion with more plant species and seasonal variations.
6. Linking detected plant parts with medicinal properties using external pharmacological databases.

---

## References

* Leafsnap: Neeraj Kumar et al., ECCV 2012
* Pl@ntNet / LifeCLEF 2016
* Flora Incognita (Mäder et al., 2021)
* Frontiers in Plant Science, ScienceDirect (2023–2025)
* MediFlora-Net, Heliyon 2025

---

## Summary

**TreeNet** is a deep learning-based medicinal plant recognition system that combines EfficientNet-B0, GAN-based data augmentation, and hyperparameter optimization to achieve high classification accuracy.
It provides a scalable, intelligent, and practical solution for identifying medicinal plants from partial plant images, bridging traditional botany and modern AI.
