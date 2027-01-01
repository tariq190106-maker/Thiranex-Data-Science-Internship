<div align="center">

<img src="assets/readme-hero.svg" alt="Thiranex Data Science Internship — Data to insight to intelligent models" width="100%">

# Data Science Internship
### Thiranex EduTech LLP

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/TensorFlow%20%2F%20Keras-Deep%20Learning-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow and Keras">
  <img src="https://img.shields.io/badge/Status-In%20Progress-168A65?style=flat-square" alt="In progress">
</p>

**A hands-on learning record in data preparation, exploratory analysis, visualization, and machine learning.**

[Internship work](#-internship-work) · [Featured project](#-featured-project-malaria-cell-classification) · [Tech stack](#-tools--technologies)

</div>

---

## Overview

This repository documents my practical work, assignments, experiments, and learning during my **Data Science Internship at Thiranex EduTech LLP**.

The notebooks follow a practical workflow: prepare data, explore patterns, build models, and evaluate results. The repository is intended as a transparent record of the work and concepts I am learning—not as a collection of production-ready systems.

## Internship at a glance

| | |
|---|---|
| **Intern** | Tariq Ahmed |
| **Role** | Data Science Intern |
| **Organization** | Thiranex EduTech LLP |
| **Duration** | 18 December 2026 – 17 January 2027 |
| **Work mode** | Remote / Project-Based |
| **Department** | Computer Science and Engineering |
| **University** | Nagaland University |
| **Roll number** | 2303335 |

## 🧭 Internship work

The work is organized by task. Each task folder contains the relevant notebook and supporting files.

| Task | Focus | Progress |
|---|---|---|
| [Task 01 — Data Cleaning and Visualization](Task%2001%20-Data%20Cleaning%20and%20Visualization/) | Data preparation, cleaning, exploration, and visual analysis | **Completed** |
| [Task 02 — Predictive Modeling Using Machine Learning](Task02-Predictive%20Modeling%20Using%20Machine%20Learning/) | Predictive modeling and malaria cell image classification | **Completed** |
| Task 03 | Machine learning | Upcoming |
| Task 04 | Model evaluation | Upcoming |

## 🔬 Featured project: Malaria cell classification

For Task 02, I built a **Convolutional Neural Network (CNN) using Keras** to classify red blood cell images into two categories:

- **Parasitized**
- **Uninfected**

<details>
<summary><strong>Project details</strong></summary>

| Component | Details |
|---|---|
| Dataset | [NIH Malaria Cell Images](https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria) |
| Dataset size | 27,558 images across two balanced classes |
| Data availability | Dataset is not stored in this repository |
| Data split | 70% training · 15% validation · 15% testing (stratified) |
| Image preprocessing | Resize to 128 × 128 and rescale |
| Augmentation | Random flips and rotations |
| Evaluation | Confusion matrix, classification report, and ROC-AUC |
| Saved model | `malaria_cnn.keras` |

</details>

**Important limitation:** The split is image-wise rather than patient-wise, so the test results may be optimistic. This is an educational project and is **not intended for medical diagnosis**.

## 🧰 Tools & technologies

| Area | Tools |
|---|---|
| Programming | Python |
| Development | Jupyter Notebook, GitHub Codespaces |
| Data manipulation | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| Machine learning | Scikit-learn |
| Deep learning | TensorFlow, Keras |
| Version control | Git, GitHub |

## 📁 Repository structure

```text
Thiranex-Data-Science-Internship/
│
├── Task 01 -Data Cleaning and Visualization/
│   ├── data_cleaning_visualization.ipynb
│   ├── task1.csv
│   ├── task1_cleaned.csv
│   └── plots/
│
├── Task02-Predictive Modeling Using Machine Learning/
│   ├── Predictive Modeling Using Machine Learning.ipynb
│   ├── malaria_cnn.keras
│   └── plots/
│
├── assets/
│   └── readme-hero.svg
├── README.md
├── requirements.txt
└── .gitignore
```

*The `plots/` entries represent supporting visualizations; exact filenames may vary as the work develops.*

## 🎯 Learning objectives

Through these tasks, I aim to:

- Build practical Python skills for data science.
- Apply data cleaning and preprocessing techniques.
- Handle missing values, outliers, and duplicate records.
- Perform exploratory data analysis (EDA).
- Communicate patterns through meaningful visualizations.
- Implement supervised machine learning and deep learning models.
- Evaluate models using appropriate performance metrics.
- Improve practical problem-solving through notebook-based experiments.

## About me

**Tariq Ahmed**  
B.Tech — Computer Science and Engineering  
Nagaland University, Kohima, Meriema

<div align="center">

*Learning · Building · Documenting*

</div>
