# Biomarkers of Aging Challenge 2024: Winning Model Descriptions

This repository hosts the methodological descriptions for the top-ranked entries in the [Biomarkers of Aging Challenge 2024](https://github.com/bio-learn/biomarkers-of-aging-challenge-2024), as referenced in the Nature Aging Correspondence *"An Open Competition for Biomarkers of Aging"* (Ying et al., 2026).

The challenge had two phases. Phase 1 (March–July 2024) ranked teams on chronological-age prediction from DNA methylation. Phase 2 (July–November 2024) ranked teams on all-cause mortality discrimination from joint methylation and proteomic data. Detailed cohort, evaluation, and benchmarking details are in the published Correspondence and the [Biolearn challenge repository](https://github.com/bio-learn/biomarkers-of-aging-challenge-2024).

## Phase 1 (chronological age prediction, MAE)

| Rank | Team | Approach | Open source? | Description |
|---|---|---|---|---|
| 1 | Darthventer (Stefan Jokiel) | SITH network: ensemble of feed-forward NNs with linear skip layer, MAE 2.45 | Description here | [phase1-1st-SITH-network.md](phase1-1st-SITH-network.md) |
| 2 | LucasCamillo (Lucas Paulo de Lima Camillo) | CpGPT: transformer foundation model fine-tuned for age, MAE 2.55 | **Yes**, MIT-licensed code at [lucascamillomd/CpGPT](https://github.com/lucascamillomd/CpGPT); preprint at [bioRxiv 2024.10.24.619766](https://www.biorxiv.org/content/10.1101/2024.10.24.619766v1) | [phase1-2nd-CpGPT.md](phase1-2nd-CpGPT.md) (summary; primary source is the linked repo and preprint) |
| 3 | ZetaPartition (Julian Reinhard) | Dense ResNet on 136,111 CpG sites from 33 GEO datasets, MAE 2.46 | Description here | [phase1-3rd-ResNet-ZetaPartition.md](phase1-3rd-ResNet-ZetaPartition.md) |

## Phase 2 (all-cause mortality, C-index)

| Rank | Team | Approach | Open source? | Description |
|---|---|---|---|---|
| 1 | Kauai | Cox proportional hazards regression on Alamar NULISAseq proteomic data, trained on UK Biobank (n = 51,969), Gompertz transform; C-index 0.844 | Description here | [phase2-1st-Kauai-Mortality-Proteomics.md](phase2-1st-Kauai-Mortality-Proteomics.md) and accompanying [PDF writeup](phase2-1st-Kauai_Mortality_Proteomics_Approach.pdf) |

## Citation

If you use any of these descriptions, please cite the parent Correspondence:

> Ying K., Paulson S., Reinhard J., Träuble J., Jokiel S., Lermer R., de Lima Camillo L. P., Träuble K., Biomarkers of Aging Consortium, Gobel D., Herzog C., Heinig M., Schunkert H., Kaminski Schierle G., Poganik J. R., Moqri M., Gladyshev V. N. *An Open Competition for Biomarkers of Aging.* Nature Aging (2026).

For CpGPT specifically, please also cite:

> de Lima Camillo L. P. *et al.* CpGPT: A Foundation Model for DNA Methylation. *bioRxiv* 2024.10.24.619766 (2024). https://doi.org/10.1101/2024.10.24.619766
