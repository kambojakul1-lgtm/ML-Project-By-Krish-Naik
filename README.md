# 🎓 Student Exam Performance Prediction

An end-to-end Machine Learning project that predicts a student's **Mathematics examination score** based on demographic information, parental education, lunch type, test preparation course, and reading and writing scores.

The project uses Python, Flask, Scikit-learn, CatBoost, and XGBoost to build a machine learning prediction system with a web-based interface.

---

## 🚀 Project Overview

Student academic performance can be influenced by several factors, including educational background, preparation, and previous examination performance.

This project analyzes student information and predicts mathematics scores using regression algorithms.

Users can enter student details through a web interface and receive an estimated mathematics score.

### ✨ Key Features

- Student examination performance prediction.
- Machine Learning regression models.
- Exploratory Data Analysis (EDA).
- Data preprocessing and feature transformation.
- Automated model evaluation and selection.
- Flask-based web application.
- Interactive student information form.
- Glassmorphism-inspired user interface.
- Instant prediction results.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning and preprocessing |
| CatBoost | Regression model |
| XGBoost | Regression model |
| Flask | Web application framework |
| HTML5 | Web page structure |
| CSS3 | UI styling |
| Jupyter Notebook | Data analysis and experimentation |

---

## 📂 Project Structure

```text
Project1/
│
├── artifacts/
│   ├── data.csv
│   ├── train.csv
│   ├── test.csv
│   ├── model.pkl
│   └── preprocessor.pkl
│
├── notebook/
│   ├── 1 . EDA STUDENT PERFORMANCE .ipynb
│   ├── 2. MODEL TRAINING.ipynb
│   └── data/
│       └── stud.csv
│
├── src/
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   │
│   ├── pipeline/
│   │   ├── predict_pipeline.py
│   │   └── train_pipeline.py
│   │
│   ├── exception.py
│   ├── logger.py
│   └── utils.py
│
├── templates/
│   ├── index.html
│   └── home.html
│
├── logs/
├── app.py
├── requirements.txt
├── setup.py
└── README.md
```

---

## 📊 Dataset Information

The project uses the Students Performance in Exams dataset.

### Dataset Features

| Feature | Description |
|---|---|
| gender | Student gender |
| race_ethnicity | Student race or ethnicity group |
| parental_level_of_education | Parent's education level |
| lunch | Lunch category |
| test_preparation_course | Test preparation status |
| math_score | Mathematics examination score |
| reading_score | Reading examination score |
| writing_score | Writing examination score |

### Target Variable

**Math Score**

The model predicts the mathematics examination score using the other student attributes.

---

## 🧠 Machine Learning Workflow

The project follows an end-to-end Machine Learning workflow.

### 1. Data Ingestion

- Load the original dataset.
- Store the raw dataset.
- Split the dataset into training and testing data.
- Save the processed CSV files.

### 2. Exploratory Data Analysis

Performed using Jupyter Notebook.

EDA includes:

- Gender distribution analysis.
- Race and ethnicity analysis.
- Parental education analysis.
- Lunch type comparison.
- Test preparation course analysis.
- Mathematics, reading, and writing score distributions.
- Correlation and score comparisons.

### 3. Data Transformation

Data preprocessing includes:

**Numerical Features**
- Missing value handling using median imputation.
- Standard scaling.

**Categorical Features**
- Missing value handling using most frequent imputation.
- One-hot encoding.
- Standard scaling with `with_mean=False`.

### 4. Model Training

The project evaluates multiple regression algorithms:

1. Random Forest Regressor
2. Decision Tree Regressor
3. Gradient Boosting Regressor
4. Linear Regression
5. XGBoost Regressor
6. CatBoost Regressor
7. AdaBoost Regressor

### 5. Model Evaluation

The models are evaluated using the R² score.

The best-performing model is selected and saved as:

```text
artifacts/model.pkl
```

The preprocessing pipeline is saved as:

```text
artifacts/preprocessor.pkl
```

### 6. Prediction Pipeline

The prediction pipeline:

- Loads the trained model.
- Loads the preprocessing object.
- Transforms the submitted student information.
- Generates the predicted mathematics score.

### 7. Flask Web Application

The Flask application provides:

- Landing page.
- Student information form.
- Prediction functionality.
- Prediction result display.

---

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Directory

```bash
cd Project1
```

### Step 3: Create a Conda Environment

```bash
conda create -n venv python=3.8 -y
```

### Step 4: Activate the Environment

```bash
conda activate venv
```

### Step 5: Upgrade pip

```bash
python -m pip install --upgrade pip
```

### Step 6: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 7: Run the Flask Application

```bash
python app.py
```

### Step 8: Open in Browser

Visit:

```text
http://127.0.0.1:5000
```

---

## 🌐 Application Pages

### 1. Landing Page

The landing page introduces the Student Exam Performance Predictor and provides navigation to the prediction form.

### 2. Prediction Page

Users provide:

- Gender
- Race or ethnicity
- Parental education
- Lunch type
- Test preparation course
- Reading score
- Writing score

### 3. Prediction Result

After submitting the form, the application displays the estimated mathematics score.

---

## 📈 Model Evaluation

The model training component uses the R² score to evaluate regression performance.

The best-performing model is selected based on the evaluation results and stored for future predictions.

---

## 🔮 Future Improvements

- Add student performance dashboards.
- Display interactive academic analytics.
- Add downloadable prediction reports.
- Implement student performance categories.
- Improve model evaluation with additional regression metrics.
- Add prediction history.
- Deploy the application to a cloud platform.
- Improve the UI with additional responsive components.

---

## 🎯 Project Objective

The primary objective of this project is to demonstrate how Machine Learning can be used to analyze student academic information and estimate examination performance.

It combines data analysis, preprocessing, regression modeling, and web application development into a single end-to-end project.

---

## 👨‍💻 Author

**Akul Kamboj**

B.Tech – Computer Science & Engineering

Interests:
- Machine Learning
- Data Science
- Python Development
- Full-Stack Development

---

## ⭐ Acknowledgements

- Krish Naik – Machine Learning project learning reference.
- Scikit-learn documentation.
- Pandas documentation.
- Flask documentation.

---

**If you find this project useful, consider giving the repository a star! ⭐**