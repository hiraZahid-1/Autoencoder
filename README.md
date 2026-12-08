# Network Intrusion Detection using Autoencoders and LSTM

This repository contains two Jupyter Notebook experiments for network intrusion detection using the NSL-KDD dataset and deep-learning methods. The experiments explore reconstruction-based anomaly detection with dense autoencoders and LSTM-based multiclass attack classification.

## Repository notebooks

| Notebook | Purpose | Approach |
|---|---|---|
| [NSL_KDDInitialResultsWithAccuracy.ipynb](NSL_KDDInitialResultsWithAccuracy.ipynb) | Initial binary anomaly-detection experiment | Dense autoencoder trained on normal traffic; reconstruction error is used as an anomaly score |
| [NetworkIntrusionDetection_using_AUTOENCODER+LSTM.ipynb](NetworkIntrusionDetection_using_AUTOENCODER%2BLSTM.ipynb) | Autoencoder and LSTM experiments | Binary autoencoder and LSTM multiclass attack-label prediction |

## 1. Initial NSL-KDD autoencoder experiment

Notebook: [NSL_KDDInitialResultsWithAccuracy.ipynb](NSL_KDDInitialResultsWithAccuracy.ipynb)

The notebook loads `NSL_KDD_AE_FULL_ANO_Label.csv`. Its displayed dataset check reports 174,719 records and 43 columns.

Workflow:
1. Encode categorical traffic attributes using dummy/one-hot variables.
2. Split the data into training and test portions.
3. Retain normal records (`Label = 0`) for autoencoder training.
4. Apply `MinMaxScaler`.
5. Train a dense autoencoder to reconstruct normal network-traffic records.
6. Calculate reconstruction error on test records.
7. Use reconstruction error as an anomaly score and evaluate using ROC/AUC and accuracy.

The displayed dense autoencoder architecture is:

```text
Input (123) -> Dense (54) -> Dense (18) -> Dense (9)
            -> Dense (18) -> Dense (54) -> Output (123)
```

The notebook's final displayed accuracy calculation is approximately **94.61%**. This is the saved result from that notebook execution, not a guaranteed result for a fresh run or a statistically repeated benchmark.

## 2. Autoencoder and LSTM experiment

Notebook: [NetworkIntrusionDetection_using_AUTOENCODER+LSTM.ipynb](NetworkIntrusionDetection_using_AUTOENCODER%2BLSTM.ipynb)

This notebook uses two prepared CSV files:
- `KDDFULLBINARY.csv` for binary anomaly detection.
- `KDDMULTICLASS.csv` for multiclass attack classification.

### Binary anomaly detection

The notebook encodes `protocol_type`, `service`, `flag`, and `Attack Type`. Normal traffic (`Attack Type = 0`) is selected for autoencoder training. `MinMaxScaler` is fitted on training data and applied to test data.

The dense autoencoder uses 54, 18, and 9 units in the encoder, with mirrored decoder layers. It is trained with Adam and MSE reconstruction loss for five epochs and a batch size of 50 in the notebook.

### LSTM multiclass classification

The multiclass section converts `Attack Type` into the target and reshapes each record to **41 features × 1 channel**. The LSTM model has 20 LSTM units, followed by dropout and dense layers. It is compiled with Adam, MSE loss, and accuracy as a metric.

**Interpretation note:** the `(41, 1)` reshape treats feature positions as LSTM steps. It does not represent a time-ordered sequence of network connections unless the source data is explicitly arranged that way.

## Dataset files

| File | Used by |
|---|---|
| `NSL_KDD_AE_FULL_ANO_Label.csv` | Initial autoencoder notebook |
| `KDDFULLBINARY.csv` | Binary autoencoder section |
| `KDDMULTICLASS.csv` | Multiclass LSTM section |

The original notebooks download these files from Google Drive using PyDrive. For local execution, download or prepare the corresponding CSV files and place them in the working directory, or update the file paths in the notebooks.

The NSL-KDD dataset is a benchmark dataset for network intrusion detection. See the [Canadian Institute for Cybersecurity NSL-KDD dataset page](https://www.unb.ca/cic/datasets/nsl.html) for dataset information and access.

Do not commit datasets to a public repository unless redistribution is permitted. Avoid uploading private or sensitive network logs.

## Installation

The notebooks were originally developed in Google Colab and use TensorFlow/Keras. A Python 3.10 environment is recommended for the legacy dependencies.

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows:

```bash
.venv\\Scripts\\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

Alternatively, open either notebook in Google Colab and upload or mount the required CSV files.

### Google Drive / Colab note

The original notebooks use PyDrive and Google Colab authentication to retrieve files from Google Drive. Outside Colab, skip the Google authentication/download cells and provide the CSV files locally using the filenames listed above.

## Evaluation and outputs

The initial autoencoder notebook calculates reconstruction errors and includes ROC/AUC-based evaluation and an accuracy calculation. The Autoencoder + LSTM notebook includes training/validation loss and accuracy plots for the LSTM model, as well as autoencoder reconstruction output.

Saved notebook outputs are historical results. New results may differ due to random initialization, data preparation, package versions, and execution environment.

## Reproducibility notes

- Run notebook cells in their intended order.
- Verify dataset filenames and column names before execution.
- Fit preprocessing transformations on training data and apply the fitted transformations to test data.
- The notebooks use older Colab-era Keras APIs. In particular, `keras.wrappers.scikit_learn.KerasClassifier` may be unavailable in newer Keras versions. This import is not required for the core autoencoder/LSTM model cells described here; remove or update it if it causes an import error and is not used.
- The saved accuracy values should not be presented as independently reproduced results.

## References

- NSL-KDD dataset: [Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/nsl.html)
- Repository: [hiraZahid-1/Autoencoder](https://github.com/hiraZahid-1/Autoencoder)

## Author

**Hira Zahid**  
GitHub: [hiraZahid-1](https://github.com/hiraZahid-1)
