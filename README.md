# Deep Learning Labs: Keras vs. PyTorch for Computer Vision

A collection of hands-on Jupyter notebooks comparing **Keras (TensorFlow)** and **PyTorch**
for computer vision tasks — covering efficient data loading, CNN-based classifiers, and
Vision Transformers (ViT), culminating in a land-use image classification project.

These labs are based on the IBM Skills Network / Cognitive Class course **DL0321EN**.

---

## Contents

### Data Loading & Augmentation
| Notebook | Description |
|---|---|
| [Data Loading and Augmentation Using Keras.ipynb](Data%20Loading%20and%20Augmentation%20Using%20Keras.ipynb) | Building efficient data loaders and augmentation pipelines with Keras |
| [Data Loading and Augmentation Using Keras-v2.ipynb](Data%20Loading%20and%20Augmentation%20Using%20Keras-v2.ipynb) | Updated version of the Keras data-loading lab |
| [Data Loading and Augmentation Using PyTorch.ipynb](Data%20Loading%20and%20Augmentation%20Using%20PyTorch.ipynb) | Building efficient data loaders and augmentation pipelines with PyTorch |
| [Memory-Based versus Generator-Based Data Loading.ipynb](Memory-Based%20versus%20Generator-Based%20Data%20Loading.ipynb) | Comparing in-memory loading against generator/streaming approaches |

### Classifiers (CNNs)
| Notebook | Description |
|---|---|
| [Train-and-Evaluate-a-Keras-Based-Classifier-v1.ipynb](Train-and-Evaluate-a-Keras-Based-Classifier-v1.ipynb) | Training and evaluating an image classifier in Keras |
| [Implement-and-Test-a-PyTorch-Based-Classifier-v1.ipynb](Implement-and-Test-a-PyTorch-Based-Classifier-v1.ipynb) | Implementing and testing an image classifier in PyTorch |

### Vision Transformers (ViT)
| Notebook | Description |
|---|---|
| [Vision-Transformers-in-Keras-v1.ipynb](Vision-Transformers-in-Keras-v1.ipynb) | Building and training a Vision Transformer in Keras |
| [Vision-Transformers-in-PyTorch-v1.ipynb](Vision-Transformers-in-PyTorch-v1.ipynb) | Building and training a Vision Transformer in PyTorch |

### Comparison & Capstone
| Notebook | Description |
|---|---|
| [Comparative-Analysis-of-Keras-and-PyTorch-Models-v1.ipynb](Comparative-Analysis-of-Keras-and-PyTorch-Models-v1.ipynb) | Side-by-side comparison of equivalent Keras and PyTorch models |
| [Land-Classification-CNN-ViT-Integration-Evaluation-v1.ipynb](Land-Classification-CNN-ViT-Integration-Evaluation-v1.ipynb) | Land classification project integrating and evaluating CNN + Vision Transformer models |

---

## Tech Stack

- **Frameworks:** TensorFlow/Keras, PyTorch, torchvision
- **Data & ML utilities:** NumPy, scikit-learn, Pillow (PIL), Matplotlib, tqdm
- **Course helper:** `skillsnetwork` (for downloading lab datasets)

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```

2. (Recommended) Create a virtual environment, then install the core dependencies:
   ```bash
   pip install tensorflow torch torchvision numpy scikit-learn pillow matplotlib tqdm httpx skillsnetwork
   ```

3. Launch Jupyter and open any notebook:
   ```bash
   jupyter notebook
   ```

> **Note:** A GPU is recommended for the Vision Transformer and land-classification
> notebooks, but the labs will also run on CPU (more slowly).

## License & Attribution

These notebooks are derived from the **IBM Skills Network (Cognitive Class) DL0321EN**
course materials and are intended for **personal and educational use**. Please review the
original course's licensing terms before redistributing.
