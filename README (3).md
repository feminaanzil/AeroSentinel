# AeroSentinel

A multi-source trust layer for detecting data-quality problems and adversarial sensor manipulation in airport environmental monitoring.

## Overview

AeroSentinel combines METAR surface weather observations with two partially independent atmospheric references, CAMS EAC4 and ERA5. It uses cross-source consistency, temporal, persistence and aerosol-context features to flag corrupted or manipulated observations before they reach downstream decision-support systems.

**Study locations:** Abu Dhabi International Airport (OMAA) and Dubai International Airport (OMDB)
**Study period:** 2020–2025 (06, 12 and 18 UTC)

## Main methodology

The notebook includes code for:

- preprocessing the METAR, CAMS EAC4 and ERA5 data
- cross-source feature engineering (54 features)
- synthetic attack injection
- chronological train/test split and expanding-window cross-validation
- comparison of 20 detectors, plus ExtraTrees training and evaluation
- feature ablation and cross-airport transfer experiments
- leave-one-attack-type-out, unseen and adaptive attack evaluation
- SHAP-based interpretability analysis
- a sensitivity check with bias offsets fitted on clean training rows only

## Attack types

Five primary synthetic attacks are evaluated: spike, drift, offset, stuck sensor and noise. Additional experiments cover unseen, adaptive, replay and coordinated attacks.

## Data

All raw data are publicly available:

- **METAR:** Iowa Environmental Mesonet (IEM) ASOS archive, https://mesonet.agron.iastate.edu
- **CAMS EAC4:** Copernicus Atmosphere Data Store (a free ADS account and API key are needed)
- **ERA5:** Open-Meteo archive API, https://open-meteo.com

The processed datasets are available from the corresponding author on reasonable request.

## How to run

The notebook `AeroSentinel.ipynb` is written for Google Colab.

1. Create the folder `MyDrive/Aerosentinental/` in Google Drive.
2. Install the dependencies: `pip install -r requirements.txt`
3. Run the notebook in order:
   - **Part 1:** downloads and fuses the three data sources into `processed/fused_6h.parquet`. Skip this part if the file already exists.
   - **Part 2:** legacy cells from the first version of the analysis, kept for reference and for the Gradio demo.
   - **Part 3:** the Revision Pipeline, which produces all results reported in the paper.
   - **Part 4:** the clean-offset sensitivity check (Section 3.1 of the paper).

Results are saved to `MyDrive/Aerosentinental/outputs_revision/`.

## Interactive demo

The notebook includes a Gradio demonstration (Part 2). It shows the detector response on archived data and allows an attack of a selected type and size to be injected interactively.

## Citation

Anzil F, Rasheed Z. AeroSentinel: A Multi-Source Trust Layer for Cyber-Physical Sensor Integrity and Adversarial Manipulation Detection in Airport Environmental Systems. Manuscript submitted to the Journal of Intelligent & Robotic Systems.

## License

MIT License. See `LICENSE`.
