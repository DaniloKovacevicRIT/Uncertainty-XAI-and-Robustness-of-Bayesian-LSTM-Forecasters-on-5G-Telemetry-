# Uncertainty, Explanation and Robustness of Bayesian LSTM Forecasters on Real 5G Telemetry

IMGS 789 final project, Danilo Kovacevic, Rochester Institute of Technology.

An LSTM that forecasts the downlink bitrate of a 5G connection is trained in six ways. The six models are a deterministic baseline, MC dropout, Bayes by Backprop, the same two methods with a mean and variance output, and a deep ensemble. Each model is tested on clean data, under noise, FGSM and PGD attacks, level shift, gradual drift and missing values, and on driving sessions as a natural shift. The project reports the error, the epistemic and aleatoric uncertainty, the calibration and the stability of SHAP explanations.

## Contents

| Item | What it is |
|---|---|
| `IMGS789_Project_BayesianLSTM.ipynb` | The full notebook with code, outputs and interpretation |
| `IMGS789_project/*.pt` | Trained weights of the six models for seeds 0, 1 and 2 |
| `IMGS789_project/val_mse.json` | Validation error of every trained model |
| `IMGS789_project/project_outputs/` | Result tables, settings, data split and figures saved by the notebook |

All numbers in the report come from the CSV files in `project_outputs`.

## How to run

Open the notebook in Colab with the button at the top of the notebook, choose a T4 GPU, and run all cells. The notebook downloads the dataset by itself. Training all models takes about an hour.

To skip training, copy the `IMGS789_project` folder into the top level of your Google Drive before running. The notebook then loads the saved weights.

## Data

The project uses the public Irish 5G dataset by Raca et al. (ACM MMSys 2020), available at https://github.com/uccmisl/5Gdataset.

## Use of AI tools

Claude (Anthropic) was used for code debugging, for literature search, for editing text and assisting wih wording and synonyms. The author set the research question, chose the methods and the data, ran the experiments, checked the results against the code. All output of the tool was reviewed, tested and edited by the author, who takes full responsibility for the content.
