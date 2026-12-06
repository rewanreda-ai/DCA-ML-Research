# Reducing Human Subjectivity in Selecting Fitting Periods for Decline Curve Analysis (DCA) Using Machine Learning

## Project Overview

Decline Curve Analysis (DCA) is widely used in petroleum engineering to analyze production trends and estimate future well performance. However, selecting the production period used for curve fitting can involve human judgment, which may introduce subjectivity and inconsistency.

This project investigates the use of Machine Learning (ML) to support the selection of suitable fitting periods for DCA. The objective is to reduce reliance on subjective manual selection by identifying patterns in historical production data.

The proposed approach is intended as a decision-support tool for petroleum engineers, not as a replacement for engineering judgment.

## Research Objective

The main objective is to develop and evaluate Machine Learning models that classify candidate production periods as:

- **Suitable**
- **Not Suitable**

The project focuses on conventional wells in the Neuquina Basin, Argentina.

## Dataset

The project uses a subset of publicly available Argentine oil and gas production data.

The dataset consists of three CSV files:

- `final_events.csv`
- `final_metadata.csv`
- `final_monthly_production.csv`

The files contain well event information, well metadata, and monthly production records.

### Dataset Source and Attribution

Original data source:

**Secretaría de Energía de la Nación (Argentina)**  
Dataset: *Producción de petróleo y gas por pozo (Capítulo IV)* and related well data.

The data is distributed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license, as stated by the source repository.

Source repository: https://github.com/Buggy69/argentina-oil-gas

This project uses a subset of the available data. The dataset is attributed to its original publisher, and the original data source is not affiliated with or endorsing this research project.

## Methodology

The project workflow includes the following main stages:

1. **Data Loading:** Loading the three source CSV files into the analysis environment.
2. **Data Preparation:** Preparing and processing the production data for subsequent analysis.
3. **Candidate Period Generation:** Generating candidate production periods, with a minimum duration of 24 months.
4. **Labeling:** Assigning Suitable and Not Suitable labels to candidate periods using predefined rules.
5. **Model Development:** Training and evaluating multiple Machine Learning classification models.
6. **Model Comparison:** Comparing model performance and selecting the Stacking approach for further evaluation.
7. **Evaluation:** Evaluating the selected model using a well-based data splitting strategy.

## Model Evaluation Strategy

To reduce data leakage, the data is split based on `well_id`, ensuring that records belonging to the same well are not distributed across training and testing sets.

The evaluation uses:

- **GroupShuffleSplit:** To create training and test sets while keeping wells separate.
- **GroupKFold:** To perform 5-fold group-based cross-validation.

The final test set contains wells that were not used during model training.

## Results

The selected Stacking model achieved the following results on the test set:

| Metric | Score |
|---|---:|
| Accuracy | 64.0% |
| Macro F1-score | 61.3% |
| Suitable Recall | 77% |
| Not Suitable Recall | 46% |

The results indicate that the model identifies Suitable periods more effectively than Not Suitable periods. This difference should be considered when interpreting the model's predictions.

## Limitations

- The candidate-period labels are generated using predefined rules and have not been validated by a petroleum engineering expert.
- Therefore, the model learns patterns associated with the rule-based labels, not confirmed expert decisions.
- The model's performance is limited by the quality and assumptions of the labeling process.
- The results should be interpreted as an initial research investigation rather than evidence of a fully validated engineering tool.

## Repository Structure

```text
DCA-ML-Research/
├── data/
│   └── dca_dataset.zip
├── notebooks/
│   └── DCA_Data_Preparation_and_Modeling.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

The extracted dataset folder is excluded from version control. The notebook extracts the uploaded ZIP file during execution.

## How to Run the Project

The notebook is designed to run in **Google Colab**.

1. Open `notebooks/DCA_Data_Preparation_and_Modeling.ipynb` in Google Colab.
2. Run the notebook from the beginning.
3. When prompted, upload `data/dca_dataset.zip`.
4. The notebook extracts the ZIP file and loads the three CSV files.
5. Continue running the notebook cells in order to reproduce the analysis and model evaluation.

## Requirements

The project uses the following Python libraries:

- pandas 2.2.3
- NumPy 2.4.6
- Matplotlib 3.10.0
- Seaborn 0.13.2
- scikit-learn 1.6.1

The exact package versions are listed in `requirements.txt`.

