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

## Running the notebook

1. Download the notebook.
2. Open it in Jupyter Notebook or Google Colab.
3. Make the dataset available at the path specified in the notebook.
4. Install the required Python packages if necessary.
5. Run the cells sequentially.

### Dataset setup

The notebook uses the `TVs-all-merged.zip` dataset provided for the assignment.

To run the notebook in Google Colab:

1. Download the dataset from the course materials.
2. Upload `TVs-all-merged.zip` to the Colab session using the Files panel.
3. Confirm that the file is located at `/content/TVs-all-merged.zip`.
4. Run the notebook from top to bottom.

The dataset is not included in this repository.

## References

The implementation draws on the MSM, MSMP and MSMP+ product duplicate detection literature. The similarity implementation is not an exact reproduction of the published algorithms but it was based on / inspired by MSM.
