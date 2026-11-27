# Reversal of transcriptional terminators as non-canonical 5′ UTR translational enhancers through high-throughput profiling and deep learning

## Overview

This repository contains the Python source code associated with the manuscript entitled **"Reversal of transcriptional terminators as non-canonical 5′ UTR translational enhancers through high-throughput profiling and deep learning."**

This study establishes terminator-derived translational enhancers (TTEs) as a new class of prokaryotic 5′ UTR regulatory elements. High-throughput Sort-Seq profiling revealed a 2,700-fold dynamic range of TTE-mediated gene expression. Deep learning and model interpretation were employed to decipher position-dependent sequence features associated with translational regulation at single-nucleotide resolution.

The computational analyses identified an AU-rich motif (WWNNWTNC) associated with high expression and a C-rich motif (NCCNNNTG) associated with repression. Complementary UTRE-Seq experiments linked TTE activity to both 30S ribosomal association and relative polysome enrichment.

This repository provides the computational workflows for deep learning-based prediction of eGFP expression, SHAP-based model interpretation, and sequence motif analysis.

## Repository Contents

| File | Description |
|---|---|
| `CNN_eGFP_Prediction.ipynb` | CNN-based prediction of eGFP expression, model training, performance evaluation, and visualization. |
| `CNN_eGFP_SHAP_Analysis.ipynb` | SHAP-based interpretation of nucleotide sequence features associated with eGFP expression. |
| `CNN_GRU_Motif_Analysis.ipynb` | CNN-GRU-based sequence analysis, motif extraction, and sequence logo visualization. |
| `requirements.txt` | Python package dependencies and version information. |
| `LICENSE` | Software license information. |

## Software Environment

The reported computational environment uses Python 3.10.11 (64-bit, Windows).

The main software dependencies are:

| Package | Version |
|---|---|
| NumPy | 1.26.3 |
| pandas | 2.0.3 |
| SciPy | 1.14.1 |
| scikit-learn | 1.6.1 |
| Matplotlib | 3.9.2 |
| seaborn | 0.13.2 |
| TensorFlow | 2.15.0 |
| Keras | 2.15.0 |
| SHAP | 0.48.0 |
| Logomaker | 0.8.7 |

The package versions are specified in `requirements.txt`.

## Installation

Clone the repository:

```bash
git clone https://github.com/CDDQAQ/Manuscript-Analysis-Code.git
cd Manuscript-Analysis-Code
```

Create and activate a Python 3.10 virtual environment (recommended).

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

The notebooks can be executed using Jupyter Notebook, JupyterLab, or another compatible Jupyter environment.

To use Jupyter Notebook, install and launch it as follows:

```bash
python -m pip install notebook
jupyter notebook
```

## Input Data

The notebooks use CSV files containing nucleotide sequences and corresponding protein expression scores derived from high-throughput Sort-Seq profiling.

Place the required input datasets in the working directory or update the input file paths in the notebooks accordingly.

## Usage

Open the corresponding Jupyter Notebook and execute the cells sequentially.

### 1. CNN-based expression prediction

Run `CNN_eGFP_Prediction.ipynb` to perform sequence preprocessing, model training, expression prediction, performance evaluation, and visualization.

### 2. SHAP-based model interpretation

Run `CNN_eGFP_SHAP_Analysis.ipynb` to investigate position-dependent nucleotide contributions to predicted protein expression.

### 3. CNN-GRU-based motif analysis

Run `CNN_GRU_Motif_Analysis.ipynb` to identify sequence motifs associated with high and low protein expression and generate sequence logos.

## Data Availability

The Sort-Seq and polysome profiling data generated in this study, including raw FASTQ files and processed UMI counts, have been deposited in the NCBI Gene Expression Omnibus (GEO) under accession number **GSE348236**.

GEO accession: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE348236

Access to the deposited data is subject to the release status of the GEO record.

## Code Availability

The custom Python code associated with this study is available at:

https://github.com/CDDQAQ/Manuscript-Analysis-Code

## Citation

If you use this code in your research, please cite the associated manuscript:

*Reversal of transcriptional terminators as non-canonical 5′ UTR translational enhancers through high-throughput profiling and deep learning.*

## License

Please refer to the LICENSE file for the terms governing the use and distribution of this code.
