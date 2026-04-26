# Phase 1, 2nd place: CpGPT (team LucasCamillo / Lucas Paulo de Lima Camillo)

**Result:** MAE 2.55 on the Biomarkers of Aging Challenge 2024 chronological-age evaluation.

> **CpGPT is fully open source.**
> - **Code:** [github.com/lucascamillomd/CpGPT](https://github.com/lucascamillomd/CpGPT) (MIT license)
> - **Preprint:** [bioRxiv 2024.10.24.619766](https://www.biorxiv.org/content/10.1101/2024.10.24.619766v1)
> - **PyPI:** `pip install CpGPT`
>
> The summary below is for convenience only; please cite and consult the upstream sources for the authoritative description.

## Overview

CpGPT (CpG Pre-trained Transformer) is a foundation model for DNA methylation, treating methylation as language and learning low-dimensional abstractions of the methylome that can be used for several downstream tasks, including chronological-age prediction.

## Inputs

DNA methylation beta values from Illumina arrays. CpGPT's CpG vocabulary covers 5,773 probes drawn from the 26 epigenetic clocks available in the `pyaging` package. Inference works well from any subset of about 200–300 CpG sites.

## Architecture

Roughly 1.6 million trainable parameters across the following modules:

- chromosome encoder
- genomic-position encoder
- beta-value encoder
- transformer encoder
- two beta-value decoders
- age decoder
- covariates decoder

## Training

- **Pretraining:** 105,850 human samples drawn from 1,566 GEO datasets, ~1,000 epochs, ~14 days on 4× NVIDIA A10G GPUs.
- **Finetuning:** 30 epochs on ComputAgeBench data.

## Performance

- Pearson correlation 0.990 between predicted and actual beta values for unseen probes.
- Correlation between age predictions across runs with different input CpG subsets is consistently above 0.999, indicating high stability.
- MAE 2.55 years on the BoA Challenge 2024 chronological-age task.

## Strengths and limitations

CpGPT's flexible input requirements (any few hundred sites from the 5,773 vocabulary) and its unsupervised pretraining make it adaptable across array platforms and downstream tasks. The current model is constrained by compute; expanding the CpG vocabulary is the natural next step.
