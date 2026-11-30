# 2.5D Deep Learning-Based Radiomics Model for Prediction of Stroke Associated Pneumonia: A Retrospective Study

## Abstract

To develop and validate a multimodal predictive model integrating radiomics, deep learning, and clinical features for individualized risk assessment of stroke-associated pneumonia (SAP) in acute ischemic stroke (AIS) patients ineligible for reperfusion
therapy. Methods: We retrospectively enrolled patients with AIS from a single center. Radiomics features were extracted from segmented acute infarct regions using standardized protocols, and deep learning (DL2.5D) models were trained on multi-slice MRI data. Clinical variables were comprehensively analyzed, with independent predictors identified via multivariable logistic regression. Feature selection and   model construction employed a multi-stage pipeline, and a nomogram was developed to visualize risk contributions. Model performance was evaluated using AUC, calibration, and decision curve analysis, with internal validation in independent cohorts. Results: Gray-level non-uniformity (GLN) and wavelet-based cluster prominence were the most powerful radiomics predictors of SAP risk. Age, free thyroxine, KWDT score, chronic obstructive pulmonary disease, and nasogastric feeding were identified as independent clinical predictors. The combined
model integrating radiomics, DL2.5D, and clinical features achieved the highest test AUC (0.924). Age and KWDT score contributed the most to risk estimation, while radiomics features provided independent prognostic value. The nomogram enabled individualized risk prediction and supported clinical decision-making. Conclusions: A multimodal model combining radiomics, deep learning, and clinical variables enables
accurate, individualized prediction of SAP risk in AIS patients. This approach may facilitate early identification of high-risk patients and guide individualized preventive strategies

## Environment

Use a Python environment with JupyterLab or Jupyter Notebook and a compatible installation of `onekey_algo`. The notebooks use NumPy, pandas, scikit-learn, Matplotlib, seaborn, joblib, OpenCV, LightGBM, XGBoost, PyRadiomics, PyTorch, MONAI, and lifelines. The code bundle does not specify package versions. Use the Onekey and PyTorch environment from the study if available.

## Data and configuration

1. Open Jupyter from the project root so that the notebooks can locate `config.yaml` and their relative input and output paths.
2. Set `radio_dir` to the dataset root. Step 0 reads `label.csv` and cropped PNG slices under `crop/`. Step 1.1 reads images and corresponding ROI masks under `images/` and `masks/`. Each image and its mask must share a filename.
3. Set `label_file` to a cohort CSV containing `ID`, `group`, and the binary outcome column specified by `task_column`. The default configuration refers to `group.csv` and uses `train` and `test` as group values. Use consistent patient IDs across all inputs. Provide the clinical CSV through `clinic_file` and the survival CSV through `survival_file`.
4. Review `extractor_settings`, which defaults to `custom_settings/exampleMR.yaml`. Set the model and subset options in `config.yaml` to match the analysis you intend to run.
5. Create `split_info/`, `features/`, `results/`, `data/`, and `img/` as needed before running cells that write to them. For deep-learning training, provide `split_info/labels.txt` with one class per line and update the study-specific model output and checkpoint paths in Steps 2.1–2.3.

## Notebook workflow

Run the notebooks in the project root from top to bottom in the order below. Match the input filenames and split settings across stages.

| Notebook | Purpose |
| --- | --- |
| [Step0-Prepare-Training-Data.ipynb](Step0-Prepare-Training-Data.ipynb) | Generate randomized cohort CSVs and 2.5D training and validation lists in `split_info/`. |
| [Step1.1-Radiomics-Modeling.ipynb](Step1.1-Radiomics-Modeling.ipynb) | Extract radiomics features, select features, train classifiers, and save predictions. |
| [Step2.1-Train-2.5D-Models.ipynb](Step2.1-Train-2.5D-Models.ipynb) | Train 2.5D classifiers from the slice lists. |
| [Step2.2-Visualize-Deep-Learning-Models.ipynb](Step2.2-Visualize-Deep-Learning-Models.ipynb) | Visualize trained models using class activation maps. |
| [Step2.3-Evaluate-Deep-Learning-Models.ipynb](Step2.3-Evaluate-Deep-Learning-Models.ipynb) | Evaluate slice predictions and generate patient-level ensemble predictions. |
| [Step2.4-Aggregate-Slice-Predictions.ipynb](Step2.4-Aggregate-Slice-Predictions.ipynb) | Aggregate slice predictions into patient-level histogram and TF-IDF features. This step reads `results/ALL_DL_PREDICTIONS.csv`. Review the commented export in Step 2.3 or supply the equivalent slice-level CSV with `ID`, `label-1`, `pred_label`, and `gt` columns. |
| [Step2.5-Structured-Feature-Modeling.ipynb](Step2.5-Structured-Feature-Modeling.ipynb) | Train classifiers using the structured features from Step 2.4. |
| [Step3.1-Clinical-Baseline-Analysis.ipynb](Step3.1-Clinical-Baseline-Analysis.ipynb) | Summarize baseline clinical characteristics and export `data/clinical_sel.csv`. |
| [Step3.2-Clinical-Modeling.ipynb](Step3.2-Clinical-Modeling.ipynb) | Train and evaluate clinical classifiers using the selected clinical variables. |
| [Step4.1-Summarize-Model-Performance.ipynb](Step4.1-Summarize-Model-Performance.ipynb) | Combine results, fit the nomogram, compare model performance, and run survival analyses. Check that the filenames under `results/` match `summary_models` and `sel_model` in `config.yaml`. |

Key outputs include feature tables in `features/`, prediction files and `ALL_results.csv` in `results/`, and clinical summary tables in `data/`.
