# Breast Cancer Prediction using Spark ML

## Project Overview
This project implements a machine learning pipeline using Apache Spark to classify breast cancer tumors as **malignant** or **benign** based on diagnostic measurements.
The goal of this project is to demonstrate how distributed machine learning can be applied to healthcare datasets for predictive analysis.

## Open Notebook in Google Colab
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1hiaK-5mcW9DmejoMZXpcFwRn4KNz8pZW?usp=sharing)


The workflow of this project includes:

- data preprocessing
- feature engineering
- model training
- hyperparameter tuning
- model evaluation

---

## Technologies Used
- Python
- Apache Spark
- Spark MLlib
- pandas
- matplotlib
- Google Colab
---

## Dataset
This project uses the **Breast Cancer Wisconsin Dataset**, which contains measurements extracted from digitized images of breast mass cell nuclei.
Each row represents a tumor sample with several diagnostic measurements.

Target variable:
- **0 → Benign**
- **1 → Malignant**
---

## Feature Engineering
To improve readability and maintain consistency in the machine learning pipeline, the original dataset feature names were renamed to more descriptive names during preprocessing.
The features are grouped into three categories.
---

## Dataset Features
### Average Measurements
These features represent the **average value of each measurement**.
| Feature | Description |
|-------|-------------|
| average_radius | average distance from center to perimeter |
| average_texture | standard deviation of gray-scale values |
| average_perimeter | mean perimeter of the tumor |
| average_area | mean area of the tumor |
| average_smoothness | local variation in radius lengths |
| average_compactness | measure of shape compactness |
| average_concavity | severity of concave portions |
| average_concave_points | number of concave regions |
| average_symmetry | symmetry of the cell nuclei |
| average_fractal_dimension | complexity of tumor boundary |
---

### Standard Error Measurements
These features represent the **standard error of each measurement**.
| Feature | Description |
|-------|-------------|
| radius_standard_error | standard error of radius |
| texture_standard_error | standard error of texture |
| perimeter_standard_error | standard error of perimeter |
| area_standard_error | standard error of area |
| smoothness_standard_error | standard error of smoothness |
| compactness_standard_error | standard error of compactness |
| concavity_standard_error | standard error of concavity |
| concave_points_standard_error | standard error of concave points |
| symmetry_standard_error | standard error of symmetry |
| fractal_dimension_standard_error | standard error of fractal dimension |
---

### Worst Measurements
These features represent the **worst (largest) observed value** for each measurement.
| Feature | Description |
|-------|-------------|
| worst_radius | worst radius measurement |
| worst_texture | worst texture measurement |
| worst_perimeter | worst perimeter measurement |
| worst_area | worst area measurement |
| worst_smoothness | worst smoothness measurement |
| worst_compactness | worst compactness measurement |
| worst_concavity | worst concavity measurement |
| worst_concave_points | worst concave points measurement |
| worst_symmetry | worst symmetry measurement |
| worst_fractal_dimension | worst fractal dimension measurement |

---

## Machine Learning Workflow
The machine learning pipeline consists of several steps:

1. Data loading using Spark
2. Data preprocessing
3. Feature vector assembly
4. Model training
5. Hyperparameter tuning
6. Model evaluation

Multiple machine learning models were trained and compared to determine the best performing model.
---

## Model Evaluation
The models were evaluated using the following classification metrics:
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

Example evaluation result:
Accuracy: 0.96  
Precision: 0.95  
Recall: 0.97  
F1 Score: 0.96  

---

## Project Structure

```
spark-breast-cancer-analysis
│
├── notebook
│   └── spark_breast_cancer_analysis.ipynb
│
├── data
│   └── breast_cancer_dataset.csv
│
├── images
│   └── confusion_matrix.png
│
└── README.md
```
---

## Running the Notebook

This project was developed using Google Colab.

You can open the notebook in Colab and run all cells to reproduce the results.

---

## Future Improvements
Possible improvements for this project include:

- adding model comparison visualization
- feature importance analysis
- deploying the model as an API
- integrating with a web application

---

## Author

AI / Machine Learning Portfolio Project

This project demonstrates practical skills in:

- machine learning
- data preprocessing
- distributed data processing using Spark
- model evaluation
