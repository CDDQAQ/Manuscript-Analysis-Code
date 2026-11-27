# Reversal of transcriptional terminators as non-canonical 5′ UTR translational enhancers through high-throughput profiling and deep learning

## Overview

This repository contains the Python source code associated with the manuscript entitled **"Reversal of transcriptional terminators as non-canonical 5′ UTR translational enhancers through high-throughput profiling and deep learning."**

The code implements deep learning models for predicting eGFP expression from nucleotide sequences, interpreting sequence determinants of expression, and identifying sequence motifs associated with high and low protein expression.

## Repository Contents

| File | Description |
|---|---|
| `CNN_eGFP_Prediction.ipynb` | CNN-based eGFP expression prediction, model training, performance evaluation, and visualization. |
| `CNN_eGFP_SHAP_Analysis.ipynb` | CNN-based prediction and SHAP-based interpretation of sequence features associated with eGFP expression. |
| `CNN_GRU_Motif_Analysis.ipynb` | CNN-GRU-based prediction, sequence motif extraction, and sequence logo visualization. |
| `requirements.txt` | Python package dependencies. |
| `LICENSE` | Software license information. |

## Software Requirements

The notebooks were developed using Python 3.10.11, as recorded in the notebook metadata. The main Python packages include:

- TensorFlow / Keras
- NumPy
- pandas
- SciPy
- scikit-learn
- Matplotlib
- seaborn
- SHAP
- Logomaker
- Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone https://github.com/CDDQAQ/Manuscript-Analysis-Code.git
cd Manuscript-Analysis-Code
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

## Input Data

The notebooks use CSV files containing two columns:

- `sequence`: Nucleotide sequence used as the model input.
- `protein score`: Numerical score representing protein expression.

Place the corresponding input CSV files in the working directory or modify the input file paths in the notebooks accordingly.

## Usage

Open the corresponding Jupyter Notebook and execute the cells sequentially.

### 1. CNN-based eGFP expression prediction

Run `CNN_eGFP_Prediction.ipynb` to perform data preprocessing, sequence encoding, CNN model training, and prediction performance evaluation.

### 2. SHAP-based model interpretation

Run `CNN_eGFP_SHAP_Analysis.ipynb` to investigate the contributions of nucleotide sequence features to predicted protein expression using SHAP.

### 3. CNN-GRU-based motif analysis

Run `CNN_GRU_Motif_Analysis.ipynb` to train the CNN-GRU model, extract sequence motifs, and generate sequence logos associated with high and low protein expression.

## Data Availability

Please refer to the Data Availability statement in the associated manuscript for information regarding access to the experimental datasets.

## Code Availability

The source code associated with this study is available at:

https://github.com/CDDQAQ/Manuscript-Analysis-Code

## Citation

If you use this code in your research, please cite the associated manuscript:

*Reversal of transcriptional terminators as non-canonical 5′ UTR translational enhancers through high-throughput profiling and deep learning.*

## License

Please refer to the LICENSE file for the terms governing the use and distribution of this code.
