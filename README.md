# GeneQ-HCC

**Explainable deep learning for liver tissue classification**

GeneQ-HCC uses gene expression measurements to classify a liver tissue sample as **hepatocellular carcinoma (HCC) tumor** or **non-tumor**. The Flask app shows the model’s probabilities for both classes, highlights the genes that influenced the result, and lets users export a PDF report.

[Explore the notebook](Carcinor.ipynb) · [Browse sample CSVs](webapp_samples/) · [View evaluation plots](graphs-results/roc_confusion.png)

> **Research use only.** This academic prototype has not been clinically validated. Its predictions should not guide diagnosis or treatment.

## What makes the model quantum-inspired?

GeneQ-HCC uses custom TensorFlow/Keras layers that run on classical hardware. The model encodes normalized gene expression values as phase and amplitude components, applies rotation-based transformations, and combines features through entanglement-inspired interactions. It requires no quantum computer.

## From a CSV to an explanation

1. **Upload** a single sample or batch of gene expression profiles in CSV format.
2. **Preprocess** the input by checking the features and applying min-max normalization.
3. **Classify** each profile and view the estimated probabilities for tumor and non-tumor tissue.
4. **Explore the prediction** with SHAP and counterfactual explanations.
5. **Export** a PDF report with the results.

The two explanation methods answer different questions.

| Question | Method | What the output means |
|---|---|---|
| Which genes influenced this prediction? | SHAP | Estimates how much each feature contributed to the model output relative to a baseline. |
| What would change the predicted class? | Counterfactual analysis | Shows hypothetical changes to input values that could change the model’s decision. |

These explanations describe model behavior. They do not establish biological causes or identify treatment targets.

## Results reported in the paper

| Metric | Reported value |
|---|---:|
| Accuracy | 97.96% |
| ROC-AUC | 0.9885 |
| Gene features analyzed | 10,000 |

The paper reports these values for its computational evaluation. Performance on independent clinical populations remains unverified.

| Model evaluation | Gene attribution |
|:---:|:---:|
| [![ROC curve and confusion matrix](graphs-results/roc_confusion.png)](graphs-results/roc_confusion.png) | [![SHAP analysis](graphs-results/shap_analysis.png)](graphs-results/shap_analysis.png) |

## Run locally

Install Python and Git, then run the following commands in PowerShell.

```powershell
git clone https://github.com/suryaprasath05/Final-year-Project.git
Set-Location Final-year-Project
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

Open the local URL printed in the terminal.

> **Model availability.** The [models directory](models/) includes a fitted scaler, feature indices, gene names, and attribution files. The initial upload does not list a separate trained neural network checkpoint. If the app reports missing weights, check the model-loading path in [app.py](app.py) and the training steps in [Carcinor.ipynb](Carcinor.ipynb) before running predictions.

### Try a sample

Start with [tumor_sample_1.csv](webapp_samples/tumor_sample_1.csv) and [nontumor_sample_1.csv](webapp_samples/nontumor_sample_1.csv). Upload each file separately and compare the class probabilities and top-ranked genes. For multiple profiles, try [tumor_batch.csv](webapp_samples/tumor_batch.csv).

Use the sample files as templates for column names and feature order. Keep identifiable patient data out of this public repository.

## Repository guide

| Path | Contents |
|---|---|
| [app.py](app.py) | Flask application entry point |
| [Carcinor.ipynb](Carcinor.ipynb) | Analysis and model development notebook |
| [requirements.txt](requirements.txt) | Python dependencies |
| [graphs-results/](graphs-results/) | Expression matrices, training history, evaluation plots, and SHAP analysis |
| [models/](models/) | Preprocessing and explanation files |
| [webapp_samples/](webapp_samples/) | Single-sample and batch CSV examples |
| [templates/](templates/) and [static/](static/) | HTML pages, CSS, and JavaScript |
| [results/](results/) | Saved JSON results |


