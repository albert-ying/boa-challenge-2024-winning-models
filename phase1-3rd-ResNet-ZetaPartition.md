# Phase 1, 3rd place: ResNet (team ZetaPartition / Julian Reinhard)

**Result:** MAE 2.46 on the Biomarkers of Aging Challenge 2024 chronological-age evaluation set; MAE 2.26 on the internal test set.

## Overview

A deep-learning approach to chronological-age prediction from DNA methylation, using a dense ResNet architecture designed to handle a high-dimensional 136,111-CpG input.

## Architecture

- Initial fully connected layer that transforms the input dimension to the residual dimension.
- Three residual blocks, each consisting of two fully connected layers with ReLU activation and a skip connection.
- A final fully connected output layer producing the age prediction.

## Training data and preprocessing

13,446 healthy samples from 33 publicly available GEO datasets (mean age 50.2 years).

Preprocessing steps:

- Mean imputation of normalized beta values
- Added 0.5 years to integer age labels to minimize discrepancies between actual and reported ages
- Excluded cross-reactive probes and sites with large variance or fluctuation

The internal train/test split was balanced by sampling young (20–24 yr), old (>95 yr), and middle-aged (24–95 yr) individuals to avoid age-distribution bias.

## Optimization

- Optimizer: Adam, with random-search hyperparameter optimization
- Loss: Mean Squared Error
- 500 epochs, batch size 64, NVIDIA A100 GPU
- Best configuration selected by lowest test-set MAE
- Linear regression fit on internal test data to remove residual linear bias

## Performance

- MAE 2.46 on the independent BoA Challenge evaluation set (n = 500)
- MAE 2.26 on the internal test set
- Small generalization gap suggests the model transfers well across populations

## Notes

Using a substantially higher number of CpG sites than prior published clocks reduces preprocessing bias and captures a more comprehensive view of the epigenetic landscape. Future directions include integration of additional data modalities and architectural changes that exploit DNA-specific structures such as CpG islands.
