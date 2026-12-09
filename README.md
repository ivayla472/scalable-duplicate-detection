# Scalable Product Duplicate Detection

This repository contains the Python implementation for the Data Mining assignment on scalable product duplicate detection.

## Project overview

The goal is to identify duplicate television product listings across different webshops while reducing the number of pairwise comparisons.

The implementation uses character n-gram representations, MinHash and Locality-Sensitive Hashing (LSH) for candidate selection, followed by MSM-inspired similarity scoring and clustering.

## Methods

- Character 3-gram and 4-gram representations
- MinHash and LSH for candidate generation
- MSM-inspired product similarity using titles and specifications
- Model-code and screen-size checks
- Cross-shop and brand restrictions
- Bootstrap evaluation and comparisons with MSMP/MSMP+ baselines

## Results

The final scalable pipeline achieved an F1 score of approximately **0.622**, using around **1.07% of all possible pairwise comparisons**.

The notebook also reports pair completeness (PC), pair quality (PQ), F1*, precision, recall and runtime measurements.

## Files

- `DataMining_Deduplication_assignment.ipynb` — implementation, experiments, evaluation and figures.

## Structure of the notebook

`DataMiningASS_v4.ipynb` runs in this order:

1. Data loading and checks (duplicates, shops, leakage checks)
2. Title normalization and character n-grams
3. MinHash and LSH banding (own implementation)
4. LSH configurations evaluated with bootstraps
5. Jaccard and logistic regression classifiers (all-pairs benchmarks)
6. Candidate-only scalable pipeline and timing
7. MSMP and MSMP+ baseline representations (own reconstructions)
8. MSM-inspired similarity and constrained single-linkage clustering
9. Document-frequency pruned n-grams
10. Full-pipeline comparison, tables, figures and significance tests

## Running the notebook

Google Colab is recommended, because two cells that save figures and tables use `google.colab`. However, Jupyter Notebook is also possible.

1. Download the dataset from https://personal.eur.nl/frasincar/datasets/TVs-allmerged.zip (not included in this repository).
2. Make sure the file is named `TVs-all-merged.zip` and upload it to Colab at `/content/TVs-all-merged.zip`.
3. Run all cells from top to bottom. Do not skip the early cells: later cells reuse their variables, and one of them checks that the MinHash prime from the LSH cell is unchanged.

The full run takes roughly half an hour.

Required packages: numpy, pandas, scipy, scikit-learn and matplotlib.

## References

The implementation draws on the MSM, MSMP and MSMP+ product duplicate detection literature. The similarity implementation is not an exact reproduction of the published algorithms but it was based on / inspired by MSM.
