# Phase 1, 1st place: SITH network (team Darthventer / Stefan Jokiel)

**Result:** MAE 2.45 on the full Biomarkers of Aging Challenge 2024 evaluation set; MAE 2.1 on the 50%-of-data public leaderboard.

## Architecture

The Skip-Improved Training Hive (SITH) network is an ensemble of strong learners, each a feed-forward (FF) neural network. The overall chronological-age prediction is the unweighted mean of all independent base-model predictions.

A single base model has approximately 500,000 parameters: a fully connected FF network with three hidden layers of 64 neurons each, ReLU activation, and an additional linear skip layer connecting the input directly to the output neuron.

## Training data

Pre-processed methylation beta values for 8,000 probes, drawn from 19 different training datasets totaling over 8,000 samples. Beta values were used as-is, without uniform preprocessing from `.idat` files and without further normalization, in order to preserve age-relevant signal in the data. Three additional independent datasets (~1,000 samples) were used for internal validation.

## Ensembling strategy for batch effects

Each base model in the ensemble was trained with one of the training datasets held out, in addition to using 90% of the remaining samples (randomly drawn). This per-base-model leave-one-dataset-out scheme controls for batch/study effects.

## Optimizer and loss

AdamW optimizer with OneCycle learning-rate scheduling (critical for stable results). The loss was an age-weighted smoothed-L1 loss, equivalent to MAE with an L2 component below a sample error of 1, used to smooth the learning process.

## Comparison to published clocks (50% public leaderboard)

| Clock | MAE |
|---|---|
| SITH network | **2.1** |
| Hannum13 | 4.7 |
| Horvath13 | 6.2 |
| Horvath18 | 4.9 |
| GP-age (71 features) | 3.8 |
| GP-age (30 features) | 4.5 |
| GP-age (10 features) | 5.1 |

## Practical notes

The SITH network is computationally efficient. The full ensemble of a few dozen base models trains in a few hours with under 4 GB of memory on a ~5-year-old GPU.

The high probe count makes SITH suitable for use across assay technologies with missing probes, which was advantageous given that the challenge's MethylationEPIC v2 dataset had only ~2 dozen public human samples at the time.

## Limitations

The model is optimized for prediction accuracy. Biological interpretation of individual probe contributions is difficult. The architecture could translate to other high-dimensional omics tasks beyond chronological age. Further gains may be possible via weighted ensembles or boosting.
