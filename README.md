# Cotton Leaf Disease Classification Using MobileNetV3-Large and CPMR

## Overview

This project presents a lightweight deep learning framework for cotton leaf disease classification using MobileNetV3-Large with Class-Prototype Margin Regularization (CPMR).

The proposed approach aims to improve feature discrimination while maintaining computational efficiency for potential agricultural applications.

## Proposed Method

The framework combines:

- **MobileNetV3-Large:** Lightweight feature extraction.
- **CPMR:** Training-time prototype-margin regularization.
- **Cross-Entropy Loss:** Conventional classification objective.
- **Confidence-Based Rejection:** Refers uncertain predictions for human inspection.

## Dataset

The dataset contains six cotton leaf categories:

1. Aphids
2. Army Worm
3. Bacterial Blight
4. Healthy
5. Powdery Mildew
6. Target Spot

Exact duplicate images were identified and excluded during dataset preparation. A group-aware splitting strategy was used to reduce leakage from related augmented images.

## Experimental Results

The best-performing configuration was CPMR with λ = 0.1.

| Configuration | Accuracy | Macro-F1 |
|---|---:|---:|
| Cross-Entropy Baseline | 93.06% | 92.32% |
| CPMR (λ = 0.1) | 94.03% | 93.19% |

The proposed configuration achieved a modest improvement over the cross-entropy baseline.

## Robustness Evaluation

The model was additionally evaluated under brightness changes, Gaussian noise and Gaussian blur. Results indicated relatively stable performance under brightness variations but reduced performance under blur.

## Repository Contents

- `Cotton-leaf-MobNetV3-large-CPMR.ipynb` — Main training and evaluation notebook.

## Technologies

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Scikit-learn
- Matplotlib

## Future Work

- Evaluation across multiple random seeds.
- Testing on diverse field-collected images.
- Improving robustness to blur and noise.
- Deployment evaluation on mobile and edge devices.

## Research Note

This repository accompanies research on lightweight cotton leaf disease classification using prototype-margin regularization. Further validation is required to establish statistical reliability and practical deployment suitability.
