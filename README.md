# Second Primary Cancer Identification

This repository contains the original C1–C7 configuration scripts and the bilingual SPC Workbench v0.3.30 for research on second primary cancer identification from longitudinal clinical narratives.

| Resource | Contents |
| --- | --- |
| [C1–C7 configuration scripts](configurations/README.md) | Standalone scripts, version mapping, dependencies, and usage |
| [SPC Workbench v0.3.30](workbench/README.md) | Local graphical interface, installation, and usage |

| [De-identified patient-level results](results/patient_level_predictions_deidentified.csv) | Reference labels and configuration-level predictions for 322 cases |

## Patient-level results

The CSV contains one row per case. The `dataset`, `case_id`, `sampling_stratum`, and `reference_label` columns identify the study split, de-identified case ID, candidate sampling stratum, and reference-standard SPC classification. The sampling stratum records candidate status at sampling. The reference label records the adjudicated classification.

| Dataset | Cases | Outputs included |
| --- | ---: | --- |
| Development | 22 | Reference labels |
| Test | 200 | Reference labels and `C1_output` through `C7_output`. For the C3 comparison, `C3_output` is the baseline with the reference case library disabled, and `C3_with_case_library_output` is C3 with the library enabled. |
| Validation | 100 | Reference labels and paired C3 outputs with the library disabled and enabled for DeepSeek-R1:32B (`C3_validation_output_*`), Gemma 4 31B (`Gemma4_validation_output_*`), and Qwen3.8-27B (`Qwen3.8_validation_output_*`). |

Prediction values are `SPC` and `non-SPC`. Blank prediction cells indicate that the column does not apply to that row's study split. The CSV contains labels and predictions only, along with the case ID and sampling metadata. Clinical narratives and local run histories are excluded. A synthetic case is available in the workbench demo.

For citation, use the [v0.3.30 code snapshot](https://github.com/crypto-joya/SPC-Identification-Workbench/tree/v0.3.30) and the [archived results CSV](https://github.com/crypto-joya/SPC-Identification-Workbench/blob/501bdac/results/patient_level_predictions_deidentified.csv).
