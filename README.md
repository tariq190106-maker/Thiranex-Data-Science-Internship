<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Data science, in practice — a dark navy banner for the Thiranex Data Science Internship, featuring a malaria CNN test-results panel with 95.91% accuracy and 94.44% parasitized recall.">
</p>

# Data Science Internship
### Thiranex EduTech LLP

### 🛠️ Technologies & Tools

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge\&logo=jupyter\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white](https://img.shields.io/badge/NumPy-013243?style=for-the-badge\&logo=numpy\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white](https://img.shields.io/badge/Pandas-150458?style=for-the-badge\&logo=pandas\&logoColor=white)" /> \</p> \<p align="center">   \<img src="[https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge\&logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge\&logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge\&logo=scikitlearn\&logoColor=white)" /> \</p> \<p align="center">   \<img src="[https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge\&logo=tensorflow\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white](https://img.shields.io/badge/Keras-D00000?style=for-the-badge\&logo=keras\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white](https://img.shields.io/badge/Git-F05032?style=for-the-badge\&logo=git\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-181717?style=for-the-badge\&logo=github\&logoColor=white)" /> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Tasks-02%2F04-blue?style=flat-square](https://img.shields.io/badge/Tasks-02%2F04-blue?style=flat-square)" />   \<img src="[https://img.shields.io/badge/CNN-Image_Classification-purple?style=flat-square](https://img.shields.io/badge/CNN-Image_Classification-purple?style=flat-square)" />   \<img src="[https://img.shields.io/badge/Test_Accuracy-95.91%25-brightgreen?style=flat-square](https://img.shields.io/badge/Test_Accuracy-95.91%25-brightgreen?style=flat-square)" />   \<img src="[https://img.shields.io/badge/Validation_AUC-0.9913-success?style=flat-square](https://img.shields.io/badge/Validation_AUC-0.9913-success?style=flat-square)" /> \</p>


**A hands-on record of cleaning data, exploring it visually, and building models that generalize — presented as two completed projects and a clear plan for what comes next.**

[Internship at a glance](#-internship-at-a-glance) · [Task progress](#-task-progress) · [Malaria CNN](#-featured-project-malaria-cell-classification) · [Task 01](#-task-01--data-cleaning-and-visualization)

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
| **Status** | 2 of 4 tasks complete; internship ongoing |

## 🧭 Task progress

<p align="center">
  <img src="./assets/readme/task-progress.svg" width="100%" alt="Task progress board showing Task 01 and Task 02 completed, and Tasks 03 and 04 planned.">
</p>

- [Task 01 — Data Cleaning and Visualization](Task%2001%20-Data%20Cleaning%20and%20Visualization/data_cleaning_visualization.ipynb) — cleaned 42 records down to 29 analysis-ready rows, handled 11 missing values and 2 salary outliers, and produced 7 visualizations.
- [Task 02 — Predictive Modeling Using Machine Learning](Task02-Predictive%20Modeling%20Using%20Machine%20Learning/Predictive%20Modeling%20Using%20Machine%20Learning.ipynb) — trained a 249,153-parameter CNN on 27,558 cell images; 95.91% test accuracy and 94.44% parasitized recall.
- **Task 03 — Machine learning:** planned.
- **Task 04 — Model evaluation:** planned.

## 🔬 Featured project: Malaria cell classification

<p align="center">
  <img src="./assets/readme/malaria-cnn.svg" width="100%" alt="Malaria CNN architecture and test results, including a confusion matrix with 2013, 54, 115, and 1952 predictions, 95.91 percent test accuracy, 94.44 percent parasitized recall, 249,153 trainable parameters, and 0.9913 validation AUC.">
</p>

For Task 02, I built a **Convolutional Neural Network (CNN) in Keras** to classify red blood cell images as **Parasitized** or **Uninfected**. The model learns features directly from cells and is evaluated with a confusion matrix, classification report, and ROC-AUC curve, with particular attention to catching parasitized cells.

| Component | Details |
|---|---|
| Dataset | [NIH Malaria Cell Images](https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria) |
| Dataset size | 27,558 images across two balanced classes (13,779 each) |
| Data availability | Dataset is not stored in this repository |
| Data split | 70% training · 15% validation · 15% test, stratified (19,290 / 4,134 / 4,134) |
| Input | 128 × 128 × 3, batched at 32 |
| Augmentation | Horizontal/vertical flips and small rotations, applied only during training |
| Model | 4 conv blocks (32, 64, 128, 128 filters) + max pooling, global average pooling, Dense 64, Dropout 0.3, sigmoid output |
| Parameters | 249,153 trainable (973.25 KB) |
| Training | Up to 20 epochs; all 20 completed with Adam 1e-3, binary crossentropy, accuracy + AUC, and early stopping (patience 4) |
| Results | 95.91% test accuracy; parasitized precision 0.9731 / recall 0.9444 / F1 0.9585; uninfected precision 0.9460 / recall 0.9739 / F1 0.9597 |
| Saved model | `malaria_cnn.keras` |

**Test-set confusion matrix** (actual rows, predicted columns):

|  | Predicted Uninfected | Predicted Parasitized |
|---|---:|---:|
| **Actual Uninfected** | 2,013 | 54 |
| **Actual Parasitized** | 115 | 1,952 |

<p align="center">
  <img src="./assets/readme/malaria-confusion-matrix.png" width="48%" alt="Confusion matrix for the malaria CNN test set">
  <img src="./assets/readme/malaria-roc.png" width="48%" alt="ROC curve for the malaria CNN test set">
</p>

<p align="center">
  <img src="./assets/readme/malaria-training-curves.png" width="88%" alt="Training and validation loss, accuracy, and AUC curves">
</p>

> **Limitation:** the split is image-wise rather than patient-wise, so test results may be optimistic. This is an educational project and is **not intended for medical diagnosis**.

### What the project demonstrates

- A complete image-classification pipeline: data discovery, EDA, stratified splitting, augmentation, training, evaluation, and artifact saving.
- Careful error analysis: the model catches most parasitized cells, while the remaining false negatives and false positives are visible in the confusion matrix.
- Honest scoping: the notebook documents an educational screening aid, not a clinical diagnostic tool.

## 📊 Task 01 — Data Cleaning and Visualization

<p align="center">
  <img src="./assets/readme/task01-pipeline.svg" width="100%" alt="Task 01 cleaning pipeline from 42 raw records to 29 analysis-ready rows">
</p>

Task 01 uses a small HR dataset to practice the data-preparation steps that precede modeling. The notebook loads 42 records with five columns, identifies 11 missing values (4 ages and 7 salaries), fills them with the median and mean respectively, removes duplicates by name and age, filters salary outliers with a 1.5×IQR rule, converts join dates to datetime, and one-hot encodes department. The result is **29 rows × 6 columns**, saved as `task 1_cleaned.csv`.

**What the notebook covers**

- Missing-value handling: 4 missing ages and 7 missing salaries, with no missing join dates.
- Data cleaning: string trimming/lowercasing, duplicate removal by `Name` + `Age`, and datetime conversion.
- Outlier handling: a 1.5×IQR rule on `Salary` removes two high-salary rows.
- Feature preparation: one-hot encoding of `Department` with `drop_first=True`, producing `Department_HR` and `Department_IT`.
- Visualization: department counts, salary distribution, salary-vs-age relationships, and a correlation heatmap.

<p align="center">
  <img src="./assets/readme/task01-salary-age.png" width="48%" alt="Scatter plot of salary versus age, colored by department">
  <img src="./assets/readme/task01-correlation.png" width="48%" alt="Correlation heatmap of the cleaned task 01 dataset">
</p>

<p align="center">
  <img src="./assets/readme/task01-department.png" width="31%" alt="Department distribution">
  <img src="./assets/readme/task01-salary.png" width="31%" alt="Salary distribution">
  <img src="./assets/readme/task01-salary-age.png" width="31%" alt="Salary versus age">
</p>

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

## 🎯 Learning objectives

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
