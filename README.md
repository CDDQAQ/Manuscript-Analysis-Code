# Reversal of transcriptional terminators as non-canonical 5′ UTR translational enhancers through high-throughput profiling and deep learning

## Overview

This repository contains the Python source code associated with the manuscript entitled **"Reversal of transcriptional terminators as non-canonical 5′ UTR translational enhancers through high-throughput profiling and deep learning."**

This study establishes terminator-derived translational enhancers (TTEs) as a new class of prokaryotic 5′ UTR regulatory elements. High-throughput Sort-Seq profiling revealed a 2,700-fold dynamic range of TTE-mediated gene expression. Deep learning and model interpretation were employed to decipher position-dependent sequence features associated with translational regulation at single-nucleotide resolution.

The computational analyses identified an AU-rich motif (WWNNWTNC) associated with high expression and a C-rich motif (NCCNNNTG) associated with repression. Complementary UTRE-Seq experiments linked TTE activity to 30S ribosomal association and relative polysome enrichment.

This repository provides the computational workflows for sequence-based prediction of eGFP expression, SHAP-based model interpretation, and sequence motif analysis.

## Repository Contents

| File | Description |
|---|---|
| `CNN_eGFP_Prediction.ipynb` | CNN-based prediction of eGFP expression, model training, performance evaluation, and visualization. |
| `CNN_eGFP_SHAP_Analysis.ipynb` | SHAP-based interpretation of nucleotide sequence features associated with eGFP expression. |
| `CNN_GRU_Motif_Analysis.ipynb` | CNN-GRU-based sequence analysis, motif extraction, and sequence logo visualization. |
| `requirements.txt` | Required Python packages. |
| `LICENSE` | Software license information. |

## Software Requirements

- Python 3.10.11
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

The required Python packages are listed in `requirements.txt`.

## Installation

Clone this repository:

```bash
git clone https://github.com/CDDQAQ/Manuscript-Analysis-Code.git
cd Manuscript-Analysis-Code
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

## Input Data

The notebooks use CSV files containing nucleotide sequences and their corresponding protein expression scores derived from high-throughput profiling.

Place the required input datasets in the working directory or update the input file paths in the notebooks accordingly.

## Usage

Open the corresponding Jupyter Notebook and execute the cells sequentially.

### 1. CNN-based expression prediction

Run `CNN_eGFP_Prediction.ipynb` for sequence preprocessing, model training, expression prediction, and performance evaluation.

### 2. SHAP-based model interpretation

Run `CNN_eGFP_SHAP_Analysis.ipynb` to investigate position-dependent nucleotide contributions to predicted protein expression.

### 3. CNN-GRU-based motif analysis

Run `CNN_GRU_Motif_Analysis.ipynb` to identify sequence motifs associated with high and low protein expression and generate sequence logos.

## Data Availability

Information regarding access to the experimental datasets is provided in the Data Availability statement of the associated manuscript.

## Code Availability

The source code associated with this study is available at:

https://github.com/CDDQAQ/Manuscript-Analysis-Code

## Citation

If you use this code in your research, please cite the associated manuscript:

*Reversal of transcriptional terminators as non-canonical 5′ UTR translational enhancers through high-throughput profiling and deep learning.*

## License

Please refer to the LICENSE file for the terms governing the use and distribution of this code.
