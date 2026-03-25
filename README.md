# Flower Species Classification Using Convolutional Neural Networks

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.19.0-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-3.13.2-D00000?logo=keras&logoColor=white)
![sklearn](https://img.shields.io/badge/scikit--learn-1.6.1-F7931E?logo=scikitlearn&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

CNN built from scratch for five-class flower image classification on the
TensorFlow Flowers dataset (3,670 images). The architecture is iteratively
improved through seven versions incorporating hyperparameter tuning, batch
normalisation, L2 regularisation, Dropout, and data augmentation, then
benchmarked against a MobileNetV2 transfer learning baseline.

---

## Results

### 01. Flower Species Classification

| Model | Accuracy | Loss | Macro F1 |
|---|---|---|---|
| v1 (Baseline) | 0.478 | 1.408 | 0.438 |
| v2 (Hyperparams) | 0.711 | 1.556 | 0.710 |
| v3 (Deeper CNN) | 0.792 | 1.197 | 0.796 |
| v4 (Regularisation) | 0.875 | 0.682 | 0.874 |
| v5 (5th Conv) | 0.880 | 0.664 | 0.880 |
| v6 (Class Weights) | 0.878 | 0.818 | 0.876 |
| **v7 (Augmentation)** | **0.905** | **0.475** | **0.904** |
| MobileNetV2 (TL) | 0.912 | 0.455 | 0.910 |

5-class image classification (Daisy, Dandelion, Roses, Sunflowers, Tulips).

For a detailed discussion of the methodology and results, see the [report](report.pdf).