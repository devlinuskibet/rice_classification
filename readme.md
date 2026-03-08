
# Rice Classification Project

## Project Overview

This project focuses on classifying two rice varieties, Arborio and Jasmine, based on their morphological traits. Machine learning models, including Logistic Regression, Random Forest, and Support Vector Machine (SVM), are used to predict rice type from features such as area, perimeter, aspect ratio, and roundness.

The project includes:
- Data exploration and visualization
- Preprocessing and feature standardization
- Baseline and advanced model training
- Hyperparameter tuning and evaluation
- Comprehensive documentation and reporting

## Environment Setup

This project is implemented in Python 3.11 using a virtual environment to isolate dependencies.

### Step 1: Install Python

Ensure Python 3.8+ is installed. Download from [Python.org](https://python.org).

```bash
python --version
```

### Step 2: Create a Virtual Environment

```bash
cd /path/to/Rice_Classification_Project
python -m venv rice_env
```

**Activate the virtual environment:**

Windows:
```bash
rice_env\Scripts\activate
```

Linux / macOS:
```bash
source rice_env/bin/activate
```

### Step 3: Upgrade pip

```bash
pip install --upgrade pip
```

### Step 4: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Step 5: Configure Jupyter Kernel

```bash
python -m ipykernel install --user --name=rice_env --display-name "Python (rice_env)"
jupyter notebook
```

Select kernel **Python (rice_env)** for all notebooks.

### Step 6: Freeze Dependencies (Optional)

```bash
pip freeze > requirements.txt
```

## Project Structure

```
Rice_Classification_Project/
├── rice_env/
├── data/
│   └── rice_arborio_jasmine.csv
├── notebooks/
│   └── rice_classification_notebook.ipynb
├── models/
│   └── trained_models.pkl
├── README.md
└── requirements.txt
```

## Running the Project

1. Activate the virtual environment
2. Launch Jupyter Notebook
3. Open `rice_classification_notebook.ipynb`
4. Select kernel **Python (rice_env)**
5. Run cells in order

## Dataset

- **Samples:** 30,000
- **Classes:** 2 (Arborio and Jasmine)
- **Features:** area, perimeter, major_axis, minor_axis, eccentricity, convex_area, extent, aspect_ratio, roundness

| Class | Samples |
|-------|---------|
| Arborio | 15,000 |
| Jasmine | 15,000 |

## Preprocessing

- **Feature Standardization:** Mean 0, standard deviation 1
- **Train-Validation-Test Split:** 21,000 / 4,500 / 4,500 (stratified)

## Model Performance

| Model | Validation Accuracy | Notes |
|-------|------------------|-------|
| Logistic Regression | 99.67% | Linear baseline |
| Random Forest | 99.8% | Feature importance insights |
| SVM | 99.8% | Selected model (RBF kernel) |

### Final Evaluation (SVM Test Set)

| Metric | Value |
|--------|-------|
| Accuracy | 99.67% |
| Precision | 99.60% |
| Recall | 99.73% |

## Key Insights

- Shape-related features dominate classification
- Strong generalization across train-validation-test sets
- SVM with RBF kernel provides optimal performance

## Future Improvements

- Feature selection to reduce redundancy
- Ensemble methods combining SVM and Random Forest
- Explore additional morphological or spectral features
