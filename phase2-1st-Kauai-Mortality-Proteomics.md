# Phase 2, 1st place: Kauai mortality model

**Result:** C-index 0.844 on the joint methylation–proteomic evaluation set (n = 349 individuals with both data types and linked survival outcomes), surpassing GrimAge V2 (0.812), GrimAge V1 (0.805), PhenoAge (0.791), and Hannum (0.781).

## Overview

A Cox proportional-hazards mortality model trained on plasma proteomic data, with biological-age outputs derived via Gompertz transformation of partial hazard scores.

## Inputs

Proteomic measurements from the Alamar Biosciences NULISAseq inflammation and CNS panels.

## Training data

51,969 UK Biobank participants with proteomic measurements and follow-up mortality data.

## Preprocessing and quality control

- Filtered out proteins with > 20% missing values
- Filtered out samples with > 30% missing values
- Removed highly correlated proteins
- Final retained set: 229 proteins
- Median imputation for remaining missing values

## Domain alignment

To align the BoA Challenge dataset with the UK Biobank training distribution, distribution-matching normalization was applied per protein:

```
set_normalized = ((set - mean(set)) / sd(set)) * sd(train) + mean(train)
```

## Model

Cox proportional-hazards regression on the 229 selected proteins. Partial-hazard scores were transformed into biological-age estimates using a Gompertz distribution with a scaling factor of 10 and a baseline age of 58 years.

## Top features (by absolute Cox coefficient)

NEFL (neurofilament light chain), AGER, GDF15 (growth differentiation factor 15), SCG2 (secretogranin II), CST3 (cystatin C), IL1R2, TAFA5, HGF, GRN, ANGPT2.

These are established markers of neurodegeneration (NEFL), inflammation/aging-related stress (GDF15, IL1R2), and renal function (CST3), supporting the model's biological interpretability.

## Full writeup

See the accompanying PDF in this repository: [`phase2-1st-Kauai_Mortality_Proteomics_Approach.pdf`](phase2-1st-Kauai_Mortality_Proteomics_Approach.pdf).
