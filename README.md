# Enhanced Polyp Segmentation in Colonoscopy Images Using DeepLabV3+

This repository contains the implementation of our project on **automatic polyp segmentation** for colonoscopy images. The work enhances the DeepLabV3+ framework with modern techniques including EfficientNet backbones, self-supervised pretraining, advanced loss functions, and ensemble learning to achieve state-of-the-art performance on the Kvasir-SEG dataset.

📄 The full methodology and results are described in [`Report.pdf`](./Report.pdf).

---

## 🚀 Project Overview

- **Objective**: Improve early colorectal cancer detection by enhancing polyp segmentation in colonoscopy images.  
- **Framework**: Based on DeepLabV3+, extended with:
  - **EfficientNet-B2 backbone** for efficient and accurate feature extraction.  
  - **Squeeze-and-Excitation (SE) modules** for channel-wise attention.  
  - **Stochastic activations** (ReLU, LeakyReLU, ELU, PReLU) for implicit regularization.  
  - **ComboLoss** (Dice + BCE) to address class imbalance and stabilize training.  
  - **Self-supervised pretraining (DINO)** on Hyper-Kvasir for domain-specific representations.  
  - **Ensemble of models** to improve robustness and boundary precision.  

---

## 📊 Results

- **Dataset**: [Kvasir-SEG](https://datasets.simula.no/kvasir-seg/) (1,000 annotated colonoscopy images) with extensive augmentation (≈24,800 samples).  
- **Pretraining**: [Hyper-Kvasir](https://datasets.simula.no/hyper-kvasir/) (unlabeled subset) for self-supervised learning with DINO.  
- **Best Model Performance** on Kvasir-SEG test set:  
  - **Dice Score**: 0.8916  
  - **IoU**: 0.8253  
  - **Precision**: 0.8961  
  - **Recall**: 0.9096  

Compared to baselines:  
- Outperformed U-Net++, ColonSegNet, and UACANet.  
- Slightly surpassed the transformer-based TransNetR in Dice, IoU, and recall.  

---

## 📂 Repository Structure

- `ResNet_Backbone.ipynb` – Baseline experiments with DeepLabV3+ + ResNet50.  
- `EfficientNet_Backbone.ipynb` – Improved backbone with EfficientNet-B2.  
- `EfficientNet_Backbone_Dino.ipynb` – SSL pretraining with DINO + EfficientNet-B2.  
- `Augmentations.ipynb` – Data augmentation experiments.  
- `Report.pdf` – Full project report with methodology, results, and analysis.  
- `.gitignore` – Ignore rules for local files.  

---

## ⚙️ Installation & Requirements

- Python 3.8+  
- Jupyter Notebook  
- PyTorch >= 1.10  
- torchvision  
- timm  
- numpy, pandas, matplotlib, seaborn, scikit-learn  

Install dependencies:

```bash
pip install torch torchvision timm numpy pandas matplotlib seaborn scikit-learn
