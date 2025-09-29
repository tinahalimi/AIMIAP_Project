# Enhanced Polyp Segmentation in Colonoscopy Images Using DeepLabV3+

This repository contains the implementation of our project on automatic polyp segmentation for colonoscopy images. The work enhances the DeepLabV3+ framework with modern techniques including EfficientNet backbones, self-supervised pretraining, advanced loss functions, and ensemble learning to achieve state-of-the-art performance on the Kvasir-SEG dataset.

The full methodology and results are described in [`Report.pdf`](./Report.pdf).

---

## Project Overview

The objective of this project is to improve early colorectal cancer detection by enhancing polyp segmentation in colonoscopy images. The framework is based on DeepLabV3+ and extended with several improvements. These include the use of an EfficientNet-B2 backbone for efficient and accurate feature extraction, Squeeze-and-Excitation (SE) modules for channel-wise attention, and stochastic activations (ReLU, LeakyReLU, ELU, PReLU) for implicit regularization. A hybrid loss function, ComboLoss (Dice + Binary Cross-Entropy), was employed to address class imbalance and stabilize training. In addition, self-supervised pretraining (DINO) was applied to the Hyper-Kvasir dataset to learn domain-specific representations, and an ensemble of models was used to improve robustness and boundary precision.

---

## Results

The project was evaluated on the Kvasir-SEG dataset, which contains 1,000 annotated colonoscopy images. To mitigate the limited dataset size, extensive data augmentation was performed, producing approximately 24,800 training samples. For self-supervised pretraining, the unlabeled subset of the Hyper-Kvasir dataset was used within a DINO framework.  

The best model achieved a Dice score of 0.8916 and an IoU of 0.8253, with precision of 0.8961 and recall of 0.9096. These results outperformed established CNN-based methods such as U-Net++ and ColonSegNet, and slightly surpassed the transformer-based TransNetR in Dice, IoU, and recall. Qualitative analysis further demonstrated improved segmentation boundaries and reliable detection of small or low-contrast polyps.

---

## Repository Structure

- `ResNet_Backbone.ipynb`: Baseline experiments with DeepLabV3+ and a ResNet50 backbone.  
- `EfficientNet_Backbone.ipynb`: Improved backbone with EfficientNet-B2.  
- `EfficientNet_Backbone_Dino.ipynb`: Self-supervised pretraining with DINO applied to EfficientNet-B2.  
- `Augmentations.ipynb`: Data augmentation experiments.  
- `Report.pdf`: Full project report with methodology, results, and analysis.  
- `.gitignore`: Ignore rules for local files.  

---

## Citation

If you use this work, please cite our project report:

Halimi, T., Dehghan, A., & Palizian, P. (2024). *Enhanced Polyp Segmentation in Colonoscopy Images Using DeepLabV3+*. Sharif University of Technology.

---

## Authors

- Tina Halimi  
- Armin Dehghan  
- Parsa Palizian  

Electrical Engineering Department, Sharif University of Technology
