# AeroSentinel

Code for the paper *AeroSentinel: A Multi-Source Trust Layer for Cyber-Physical Sensor Integrity and Adversarial Manipulation Detection in Airport Environmental Systems* (Femina Anzil and Zainab Rasheed, Emirates Aviation University).

AeroSentinel checks airport weather reports (METAR) against two separately produced, partially independent atmospheric references, CAMS EAC4 and ERA5, and flags observations that look corrupted or manipulated. It is a retrospectively validated research prototype and is not ready for operational use.

- **Airports:** Abu Dhabi (OMAA) and Dubai (OMDB)
- **Period:** 2020–2025, at 06, 12 and 18 UTC
- **Attacks:** all attacks are synthetic; no public set of confirmed METAR manipulations exists

## Repository contents

| File | Purpose |
|---|---|
| `AeroSentinel.ipynb` | Final analysis notebook, with saved outputs |
| `requirements.txt` | Python dependencies |
| `LICENSE` | MIT License |

## Main results

The two experiments use different periods and feature sets, so their scores should not be compared directly.

| | Main benchmark | Forecast-reference experiment |
|---|---|---|
| Period | 1 Jan 2020 – 31 Dec 2025 | 23 Mar 2021 – 31 Dec 2025 |
| Features | 54 | 52 (no dust features) |
| Training / test rows | 7,890 / 5,260 | 5,208 / 5,260 |
| Attacked test rows | 481 | 457 |
| AUROC | 0.928 | 0.956 with forecasts, 0.953 with reanalyses |

The selected detector is ExtraTrees. On the main benchmark it reaches average precision 0.830, precision 0.967, recall 0.676 and a false-positive rate of 0.23% at the frozen threshold of 0.359.

**Known limits:** recall is low for stuck sensors not seen in training (0.048), replay (0.154) and attacks that mimic ERA5 (0.182), and zero when all three sources are falsified together.

## Where to find each result

| Paper section | Notebook section |
|---|---|
| 3.1 Data and split; clean-offset check (final model) | 1; 12.6 |
| 3.2 Features | 3 |
| 3.3 Attack injection | 2 |
| 3.4 Detectors and validation | 4–6 |
| 4.1–4.2 Benchmark, recall by attack type, Fig. 1 | 7–9 |
| 4.3 Significance tests; natural extremes | 9; 12.4 |
| 4.4 Ablation; cross-airport transfer | 10; 11 |
| 4.5 SHAP, Fig. 2 | 10 |
| 4.6 Unseen attacks, LOF second tier, persistence gate | 12 |
| 4.7 Overnight gap; forecast references | 13; 14 |

Results for the five injection seeds (paper Section 4.1) are in notebook Section 12.5. Notebook Section 15 compares 47 key values from the paper with the computed values; all 47 match.

## Data

The raw data are publicly available:

- **METAR:** Iowa Environmental Mesonet ASOS archive, https://mesonet.agron.iastate.edu
- **CAMS EAC4:** Copernicus Atmosphere Data Store, https://ads.atmosphere.copernicus.eu (free account and API key needed)
- **ERA5:** Open-Meteo archive API, https://open-meteo.com
- **GFS and IFS forecasts:** Open-Meteo historical forecast API

The notebook starts from processed tables, which are not stored here. They are available from the corresponding author on reasonable request, together with the saved result files.

The download and fusion code is in Part 1 of an [earlier version of the notebook](https://github.com/feminaanzil/AeroSentinel/blob/56177770d699a0c00ca281bb0c7884dce1dd3d53/AeroSentinel.ipynb). Part 4 of that version contains the clean-offset check for all 20 detectors. Its Part 2 holds superseded early results that differ from the paper and should not be used.

## How to run

The saved outputs can be read on GitHub without running anything. To run the notebook in Google Colab:

1. Create the folder `MyDrive/Aerosentinental/` (spelled this way in the code). To use another location outside Colab, set the `AERO_DIR` environment variable.
2. Put these files in `processed/`: `metar_6h.parquet`, `eac4_clean.parquet`, `era5_openmeteo_6h.parquet` and `fused_6h.parquet`.
3. Put these files in `outputs_revision/`:
   - `bench_partial.joblib`: saved tuning results and test scores. Without it, set `RETUNE = True` in Section 7 (about 1.5 hours).
   - `cache_shap_7f3a9c702d.joblib`: saved SHAP values. Recomputed if missing.
   - `cache_live_forecasts_7f3a9c702d.joblib`: archived forecasts. Downloaded again if missing.
4. Choose *Runtime → Run all*. Results are written to `outputs_final/`.

The four deep detectors are not exactly repeatable, so a full re-tuning run can give slightly different values for them.

The published run used Python 3.13 and scikit-learn 1.6.1; the last notebook section lists the other versions. Outside Colab, install the dependencies with `pip install -r requirements.txt`.

## Citation

Anzil F, Rasheed Z. AeroSentinel: A Multi-Source Trust Layer for Cyber-Physical Sensor Integrity and Adversarial Manipulation Detection in Airport Environmental Systems. Manuscript submitted to the *Journal of Intelligent & Robotic Systems*.

## Contact

Femina Anzil, 10382704@eau.ac.ae

## License

MIT License. See `LICENSE`.
