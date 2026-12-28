# Brain Haemorrhage Detection in CT Scans

Individual university deep learning project (VILNIUS TECH, 2026).
**Goal:** detect whether a CT slice shows a brain haemorrhage, and outline where it is.

## What I did
- Explored CT scans from 75 patients (2,814 slices, 11.3% with haemorrhage)
- Split the data by patient to avoid leakage
- Compared six classification models
- Ran segmentation experiments with U-Net, Attention U-Net, ResUNet and U-Net++

## Results
- Best classifier: DenseNet-121, test AUC 0.87 (95% CI 0.76–0.94)
- The first segmentation model predicted no bleeding at all; a weighted loss fixed this

## Limitations
Small test set and a single random seed, so differences between models are uncertain. Not for medical use.

## Tools
Python, PyTorch, timm, segmentation-models-pytorch, Google Colab.
Parts of the code were developed with AI assistance.

## Data
PhysioNet: Computed Tomography Images for Intracranial Hemorrhage Detection and Segmentation (v1.3.1). The dataset is not included here.
