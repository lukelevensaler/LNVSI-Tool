
# LNVSI Tool (Levensaler Neogastropod Venomic Similarity Index Tool)

A PyQt6-based GUI application for analyzing spectrophotometry data from Levensaler Immobilized Metal Chelate Affinity Labelling Assay (LIMCALA)-based marine Neogastropod venomic analysis with the SAP classical machine learning-based Levensaler Neogastropod Venomic Similarity Indexing (LNVSI) algorithm

> [!IMPORTANT]
> This repository is part of a failed attempt to create a new assay for conotoxin-like peptide screening based off of metal-thiolate labelling.
> The preprint that was rejected after peer review from Scientific Reports can be found at https://doi.org/10.21203/rs.3.rs-10988105/v1

## Features

- PyQt6 GUI
- Robust CSV import and JSON-based autosave
- Region-segmented spectral deconvolution with lmfit
- Machine learning-powered similarity metrics
- FDR-corrected statistical testing
- Export results as CSV, PDF, or XLSX (to Downloads)
- Detailed logging and error handling

# How to Install and Launch (zsh/bash commands)

1. `python3 -m venv .venv`
2. `source .venv/bin/activate`
3. `pip install -r requirements.txt`
4. To launch; `python3 src/main.py`

## File Structure

- `src/` — Main application code
- `assets/` — Images, stylesheets
- `requirements.txt` — Python dependencies

## Logging

- Logs and Autosave file can be found in the LNVSI Tool Utilities Directory the application creates upon usage in your "~" directory (home directory)

## Exported Results

- All exports (CSV, PDF, XLSX) are saved to your Downloads directory by default.
- The Percentage Similarity data is saved and displayed via the main.py UI to 4 decimal places no matter what (not significant figures).
- The p-values are, conversely, saved and displayed with 6 significant figures (not just rote decimal places).

---

Created by Luke Levensaler, 2025


