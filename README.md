# HR Analytics & Employee Attrition Prediction System

A web app that studies employee data, predicts which employees are likely to leave the company, and suggests what HR can do to keep them.

## The problem

When a good employee leaves, the company loses money and time hiring and training someone new.
If HR can spot early which employees are likely to leave, they can act before it happens.

This project answers three questions:
1. **How many** employees are leaving, and from which groups?
2. **Who** is likely to leave next?
3. **Why**, and what can HR do about it?

## The dataset

- IBM HR Analytics Employee Attrition dataset (sample data made by IBM, not a real company).
- 1,470 employees and 31 columns, such as age, monthly income, job role, overtime, years at the company and job satisfaction.
- The `Attrition` column says whether the employee left (`Yes`) or stayed (`No`). About **16%** of employees left.

## How it works

```text
Raw data (DATASET/)
   │  cleaned in notebook 01
   ▼
Clean data (data/*.csv)
   │  train_model.py trains 3 models and keeps the best one
   ▼
Saved model (models/)
   │  app.py loads it and gives every employee a risk score
   ▼
Web dashboard (Flask + Chart.js)
```

1. **Training** (`train_model.py`): the data is split into 70% for training and 30% for testing.
   Three models are trained: Logistic Regression, Random Forest and Gradient Boosting.
   The one with the best ROC-AUC score is saved.
2. **Risk score** (`app.py`): every employee gets a chance of leaving, from 0% to 100%.
   - **Low**: under 20%
   - **Medium**: 20% to 40%
   - **High**: 40% or more
3. **Reasons and actions** (`app.py`): simple rules point out warning signs and suggest an action.
   For example, *"Works overtime → review workload"* or *"3+ years since last promotion → plan a career review"*.

## Results

Scores on the 30% test data (employees the models had not seen):

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| **Logistic Regression** (used in the app) | 0.794 | 0.418 | **0.718** | **0.528** | **0.830** |
| Random Forest | 0.828 | 0.447 | 0.296 | 0.356 | 0.780 |
| Gradient Boosting | 0.850 | 0.581 | 0.254 | 0.353 | 0.789 |

**Why Logistic Regression?** It has the best ROC-AUC, and it catches about **72%** of employees who really left (recall).
The other two models have higher accuracy, but they miss most of the people who leave. Since only 16% of employees leave,
a model that guesses "stays" for almost everyone still looks accurate while being useless for HR.

What the numbers mean:
- **Accuracy**: out of all employees, how many the model guessed correctly.
- **Precision**: out of the employees the model said would leave, how many really left.
- **Recall**: out of the employees who really left, how many the model caught.
- **F1**: one score that balances precision and recall.
- **ROC-AUC**: how well the model tells leavers apart from stayers. 1.0 is perfect, 0.5 is the same as guessing.

## Pages in the app

| Page | What it shows | Who can open it |
|---|---|---|
| **How It Works** | Short guide: what the app does, the steps, risk levels and pages | Everyone |
| **Overview** | Key numbers, insights and charts of who is leaving, with filters | Everyone |
| **Predict Employee** | Enter an employee's details and see their risk. Change values to see what lowers it | Admin, HR |
| **High-Risk Employees** | List of current employees most likely to leave, with reasons and a CSV download | Admin, HR |
| **Model Performance** | Comparison of the three models | Everyone |
| **Account** | Change your password | Everyone |

There are three user roles: **Admin**, **HR analyst** and **Viewer**. A Viewer only sees overall charts,
not details of single employees, because salary and risk data is private.

## Project structure

```text
├── CODE/                     # Jupyter notebooks (analysis)
│   ├── 01_Data_Preparation.ipynb
│   ├── 02_Data_Modeling.ipynb
│   ├── 03_Data_Visualization.ipynb
│   └── 04_Statistical-Analysis.ipynb
├── DATASET/                  # Raw dataset
├── data/                     # Clean dataset used by the app (+ users.db, created on first run)
├── models/                   # Saved model, column list and test scores
├── static/                   # CSS and JavaScript
├── templates/                # HTML pages
├── utils/
│   ├── auth.py               # Login, roles and passwords
│   └── preprocess.py         # Turns employee data into model input
├── app.py                    # Web app
├── train_model.py            # Trains and saves the models
└── requirements.txt
```

## How to run (Windows)

Tested with Python 3.13.

```bash
# 1. Create and turn on a virtual environment
python -m venv venv
venv\Scripts\activate

# 2. Install the packages
pip install -r requirements.txt

# 3. Start the app
python app.py
```

Open http://localhost:5000 in your browser.

**First login:** on the first run the app creates a user called `admin` and prints its password in the terminal, like this:

```text
[auth] First admin created: username=admin  password=...
```

Log in with it, then change the password on the **Account** page.
To choose the password yourself, set it before the first run:
`$env:ADMIN_PASSWORD="yourpassword"` in PowerShell, or `set ADMIN_PASSWORD=yourpassword` in Command Prompt.

**Retrain the model (optional):** `python train_model.py`

**Run the notebooks (optional):** they need a few more packages.

```bash
pip install notebook matplotlib seaborn scipy hvplot
jupyter notebook
```

Run notebook `01` first, because it creates the clean data file that notebooks `03` and `04` use.

## Limitations

- The data is sample data from IBM, so the results show the method, not a real company.
- The reasons shown for each employee come from simple rules, not from the model itself.
- The model uses personal details such as gender, age and marital status. A real company should check that
  this does not treat any group unfairly, or remove these columns.
- Users can only be added directly in the database. There is no page for it.

## Tech stack

- **Backend**: Python, Flask
- **Machine learning**: scikit-learn, pandas, NumPy, joblib
- **Frontend**: HTML, CSS, JavaScript, Chart.js
- **Analysis**: Jupyter Notebook, Matplotlib, Seaborn, SciPy, hvPlot
