# Data Science Internship | Thiranex EduTech LLP

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-D00000?logo=keras)
![Status](https://img.shields.io/badge/Status-In%20Progress-success)

[![Architecture Diagram](https://gitdiagram.com/diagram-badge.svg)](https://gitdiagram.com/tariq190106-maker/thiranex-data-science-internship?utm_source=readme&utm_medium=badge)
[![Ask DeepWiki](https://img.shields.io/badge/DeepWiki-Explore%20Documentation-blue?logo=readthedocs)](https://deepwiki.com/tariq190106-maker/Thiranex-Data-Science-Internship)

> A practical documentation of my Data Science Internship, covering data preprocessing, exploratory data analysis, visualization, and machine learning.

## About

This repository documents my practical work, assignments, experiments, and learning journey during my **Data Science Internship at Thiranex EduTech LLP**.

It contains Jupyter notebooks covering data preprocessing, exploratory data analysis, visualization, machine learning, and model evaluation.

## Internship Details

| Detail | Information |
|---|---|
| Intern Name | Tariq Ahmed |
| Roll Number | 2303335 |
| Organization | Thiranex EduTech LLP |
| Internship Role | Data Science Intern |
| Duration | 18 December 2026 – 17 January 2027 |
| Work Mode | Remote / Project-Based |
| Department | Computer Science and Engineering |
| University | Nagaland University |

## Internship Tasks & Progress

| Task | Description | Status |
|---|---|---|
| Task 01 | [Data Cleaning and Visualization](Task%2001%20-Data%20Cleaning%20and%20Visualization/) | Completed |
| Task 02 | [Predictive Modeling Using Machine Learning](Task02-Predictive%20Modeling%20Using%20Machine%20Learning/) | Completed |
| Task 03 | Machine Learning | Upcoming |
| Task 04 | Model Evaluation | Upcoming |

## Task 02: Malaria Cell Classification

A Convolutional Neural Network (CNN) built with Keras that classifies red blood cell images as **Parasitized** or **Uninfected**.

- **Dataset:** [NIH Malaria Cell Images](https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria), 27,558 images in two balanced classes (not stored in this repository)
- **Split:** 70% training, 15% validation, 15% test (stratified)
- **Preprocessing:** resizing to 128×128, rescaling, random flips and rotations
- **Evaluation:** confusion matrix, classification report, and ROC-AUC
- **Saved model:** `malaria_cnn.keras`

**Limitations:** the split is image-wise rather than patient-wise, so test scores may be optimistic. This is a learning project and not for medical diagnosis.

## Technologies & Tools

- **Programming:** Python
- **Development Environment:** Jupyter Notebook, GitHub Codespaces
- **Data Manipulation:** NumPy, Pandas
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Deep Learning:** TensorFlow, Keras
- **Version Control:** Git & GitHub

## Repository Structure

```text
Thiranex-Data-Science-Internship/
│
├── Task 01 -Data Cleaning and Visualization/
│   ├── data_cleaning_visualization.ipynb
│   ├── task1.csv
│   ├── task1_cleaned.csv
│   └── (plots)
│
├── Task02-Predictive Modeling Using Machine Learning/
│   ├── Predictive Modeling Using Machine Learning.ipynb
│   ├── malaria_cnn.keras
│   └── (plots)
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Learning Objectives

- Develop practical skills in Python for Data Science.
- Understand data cleaning and preprocessing techniques.
- Handle missing values, outliers, and duplicate records.
- Perform Exploratory Data Analysis (EDA).
- Create meaningful data visualizations.
- Implement supervised machine learning and deep learning models.
- Evaluate models using appropriate performance metrics.
- Develop practical problem-solving skills using Python.

---

**Tariq Ahmed**  
B.Tech – Computer Science and Engineering  
Nagaland University, Kohima, Meriema

*Learning • Building • Documenting*