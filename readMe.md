# Cancer prognosis and diagnosis using Scaden

This README provides the workflow for our project with our data and can be adapted for own data.

In this project Scaden is used to predict the cellfractions of bulk-RNA data. The predicition is then used by our binary classifier to identify if the bulk-RNA sample is from a healthy or cancerous tissue.

Our data can be found [here](https://box.fu-berlin.de/f/419148363). What needs to be downloaded is described under "Setup".

Our git can be found [here](https://git.imp.fu-berlin.de/leamalih97/dsls_group_4/-/tree/main/).

The code is written by Lea Hein and Jule Brenningmeyer. Only the notebook processing_scRNA_data.ipynb was original written by the authors of Scaden and modified by us. Furthermore, ChatGPT was used to write some of the markdown cells.


## Setup

Create the folder `data` in the same folder as `source`. There, the data files will be stored.

###  Store scRNA data

1. Store healthy data:
    - Download file `scRNA_pbmc_data_processed.h5ad` from the FU-box and save it in the folder `data`.
2. Store cancerous data:
    - Download the folder `scRNA_AML` in the FU-Box (It contains 4 datasets) and extract it in the folder `data`.
    - Extract the files in the folder and also the files (`barcodes`, `features` and `matrix`) in there.

### Store bulkRNA data

- Store healthy data:
    - Download file `healthy_AML_bulk_data_all` from the FU-box and save it in the folder `data`.
- Store cancerous data:
    - Download the file `cancerous_AML_bulk_data` from the FU-Box and save it in the folder `data`.

### resulting folder structure

This should be the folder structure after downloading and extracting all the data:

- `data`
    - `scRNA_AML`
        - `C6-3_Pre_filtered_feature_bc_matrix`
            - `barcodes.tsv`
            - `features.tsv`
            - `matrix.mtx`
        - `C6-24_Pre_filtered_feature_bc_matrix`
            - ...
        - `C6-29_Pre_filtered_feature_bc_matrix`
            - ...
        - `C6-45_Pre_filtered_feature_bc_matrix`
            - ...
    - `healthy_AML_bulk_data_all.txt`
    - `cancerous_AML_bulk_data.txt`
- `source`
    - ...


### Install Dependencies

We used Python 3.9.

The required packages can be found in the `requirements.txt` and installed with:

```bash
pip install -r requirements.txt
```


## Usage

All notebooks can be found in the folder `source` and are designed to be run in the following order. Note that several notebooks need to be run multiple times and that user inputs are required as described in the according cells.

1. **Processing scRNA**: `processing_scRNA_data.ipynb`
    - Resulting files: `_norm_counts.txt`, `_celltypes.txts`, `celltypes100_top_genes.txt`
    - Tasks: cell and gene filtering, filter outliers, log transformation, cell-wise normalization, gene filtering.
    - Additional information: The Jupyter notebook contains the right settings for the datasets AML_scRNA_data_3, AML_scRNA_data_29 and AML_scRNA_data_45. For other datasets, the notebook asks for input at the required positions. Run the notebook 3 times, once for each dataset (user input first round 3, second round 29, third round 45).
2. **Simulate bulk data**: `simulate_bulk_data.ipynb`
    - Resulting files: are saved in the folder `simulated_bulk_data/{dataset}.h5ad`
    - Tasks: simulating bulkRNA (following parameters are required: number of cells which should contribute to a sample, number of bulk samples which should be generated)
    - Additional information: Run the notebook 3 times, once for each dataset.
3. **Merge simulate bulk data**: `merge_simulate_bulk_data.ipynb`
    - Resulting file: `data/AML_merged_bulk_data.h5ad`
    - Tasks: merges all cancerous datasets and the healthy datasets saved in the folder `data/simulated_bulk_data`
    - Additional information: 
        - move the file `data/scRNA_pbmc_data_processed.h5ad` to the folder `data/simulated_bulk_data/` before executing the notebook to also use the healthy sc data in the next steps.
        - run the notebook once to merge all datasets
4. **Train Scaden**: `train_scaden.ipynb`
    - Resulting models: are saved in the folder `models/{model_name}`
    - Tasks: processes the training data (selecting of intersection, log2 transformation, MinMaxScaler), trains a Scaden model
    - Additional information: Run once for one model. If you want to use the model for predictions of multiple datasets, you need to use all of them for pre-processing
5. **Predict cell fractions with trained Scaden model**: `run_trained_scaden_model.ipynb`
    - Resulting files: are saved in the folder `results/{model_name}/scaden_predictions_{bulkdata_name}.txt`
    - Tasks: Predicts the cell fraction of a given bulkRNA dataset with a given Scaden model
    - Additional information: run two times, once for healthy (user input = 0) and once for cancerous data (user input = 1)
6. **Determine settings for classifier**: `determine_settigs_for_cancer_classifier_AML.ipynb`
    - Resulting files: No files are created. The resulting plot and the best settings are printed or viewed in the notebook.
    - Tasks: Determine the best settings for the binary classifier to distinguish between healthy and cancerous tissue based on the output of our trained Scaden model
    - Additional information: Run the notebook and remember the best setting for the next notebook.
7. **Cancer classifier**: `cancer_classifier_AML.ipynb`
    - Resulting model: is saved in the folder `models/{model_name}` with the name `trained_model.pkl`
    - Resulting plots: The plots are not saved, only displayed in the notebook
    - Tasks: In this notebook our binary classifier is trained and evaluated


## Additional Notebooks

Additional notebooks that we used for further tests and evaluations be found in [our git repo](https://git.imp.fu-berlin.de/leamalih97/dsls_group_4/-/tree/main/).

- The "clean" version with all the mentioned notebooks with Comments and instructions can be found in the folder `final_project_abgabe`.
- The "clean" version with an additional evaluation of Scaden and with all the mentioned notebooks with comments and instructions can be found in the folder `final_project_with_Scaden_evaluation`.
- A folder with additional notebooks (For testing and not well documented) can be found in the folder `final_project`.


