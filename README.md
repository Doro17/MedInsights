# MedInsights – AI-Based Disease Prediction System

## 1. Project Overview

**MedInsights** is an educational, symptom-based disease prediction web application built with **Flask** and **scikit-learn**. Users select or enter symptoms through a web interface, and the application uses a pre-trained **Support Vector Classifier (SVC)** (`models/svc.pkl`) to predict a matching condition from 41 supported diseases and display structured reference information (description, precautions, medications, diet suggestions, and workout recommendations).

---

## 2. Problem Statement

People experiencing multiple symptoms often struggle to organize what those symptom combinations may relate to before speaking with a clinician. From an academic machine learning perspective, mapping multi-symptom combinations to candidate conditions requires converting human-readable symptom names into a fixed-order numerical feature vector that a trained classification model can evaluate consistently.

---

## 3. Objectives

- Provide a simple web interface where users can select symptoms from checkboxes or type comma-separated symptom names.
- Convert user-selected symptoms into a consistent 132-feature binary input vector matching the model's training feature order.
- Predict the corresponding disease label using the pre-trained **Support Vector Classifier (SVC)** saved in `models/svc.pkl`.
- Retrieve and present associated reference details (description, precautions, medications, diet, and workout suggestions) from curated CSV datasets.

---

## 4. Technologies Used

- **Python** (tested on Python 3.12)
- **Flask** (`3.1.0`) – web server, routing, and Jinja2 template rendering
- **scikit-learn** (`1.3.2`) – Support Vector Classifier (`SVC`) model loading and inference
- **pandas** (`2.2.3`) – loading CSV datasets and constructing the named feature input frame
- **NumPy** (`1.26.4`) – initializing and populating the 132-element binary symptom vector
- **Bootstrap 5.3** & **HTML/CSS/JavaScript** – responsive web UI, symptom checkbox synchronization, and result modals

---

## 5. Machine Learning Approach (SVC)

MedInsights uses a **Support Vector Classifier (`sklearn.svm.SVC`)** serialized in `models/svc.pkl`.

Inspecting `models/svc.pkl` confirms the following model configuration:

- **Algorithm**: `sklearn.svm._classes.SVC`
- **Kernel**: `linear` (`C=1.0`, `decision_function_shape='ovr'`)
- **Input features**: `132` binary symptom features (`n_features_in_ = 132`), with stored `feature_names_in_` matching the 132 symptom columns of `datasets/Training.csv`
- **Output classes**: `41` integer-encoded disease classes (`0` through `40`)

> **Note on training history:** The original standalone script used to train `models/svc.pkl` was not present in the recovered workspace. Inference in `app.py` loads the existing pre-trained `models/svc.pkl` directly without retraining or modifying the model.

---

## 6. Dataset Description

All datasets live in `datasets/` (with original filenames preserved):

| File | Purpose |
| :--- | :--- |
| `Training.csv` | Symptom-disease dataset with 4,920 rows and 133 columns (132 binary symptom indicators `0`/`1` plus the `prognosis` disease label across 41 classes). |
| `symtoms_df.csv` | Symptom-to-disease mapping reference table (`Disease`, `Symptom_1`–`Symptom_4`). |
| `description.csv` | Brief overview text for each supported disease. |
| `precautions_df.csv` | Up to four recommended precautionary steps per disease (`Precaution_1`–`Precaution_4`). |
| `medications.csv` | Reference medication lists associated with each disease. |
| `diets.csv` | Reference dietary suggestions associated with each disease. |
| `workout_df.csv` | Reference lifestyle/workout suggestions associated with each disease. |

---

## 7. Data Preprocessing Workflow

In beginner-friendly terms, here is how data is structured and prepared for the SVC model:

1. **Symptom-Disease Dataset Structure (`Training.csv`)**: Each row represents a symptom profile across 132 binary columns (`1` if the symptom is present, `0` if absent) and a target `prognosis` column naming one of 41 diseases.
2. **Consistent Feature Ordering (`symptoms_dict`)**: A dictionary maps every symptom name to its fixed column index (`0` to `131`), matching `Training.csv` and `svc.feature_names_in_` in exact order.
3. **Converting User Symptoms to a Numerical Vector**: When a user submits symptoms, `app.py` initializes a 132-element vector of zeros (`np.zeros(132)`) and sets the index for each matched symptom to `1.0`.
4. **Creating the Model Input**: The 132-element vector is wrapped into a single-row `pandas.DataFrame` with the 132 ordered symptom column names so the feature order matches training exactly.
5. **Disease Label Mapping (`diseases_list`)**: The 41 disease labels are encoded as integers `0`–`40` (matching alphabetical `LabelEncoder` ordering of `prognosis`). `svc.predict(...)` returns an integer class ID, which `diseases_list` maps back to the human-readable disease name.
6. **Model Loading at Startup**: `app.py` loads `models/svc.pkl` once at startup using Python's `pickle` module and relative `pathlib` paths. No external feature scaling or additional transformations are applied, because the inputs are already binary (`0`/`1`) indicators.

---

## 8. Application Workflow

1. **Symptom Input (`/`)**: The user selects symptoms via checkboxes (which automatically populate the input field) and/or types comma-separated symptom names.
2. **Feature Encoding (`/predict`)**: `get_predicted_value()` converts matched symptoms into the 132-feature binary vector. If no valid symptoms are provided, a clear warning prompt is shown.
3. **SVC Prediction**: `svc.predict()` predicts the integer disease class, which is mapped to the disease name via `diseases_list`.
4. **Reference Lookup (`helper()`)**: Using the predicted disease name (with whitespace/spelling normalization for minor dataset inconsistencies), `helper()` retrieves description, precautions, medications, diets, and workouts from the CSV files.
5. **Results Display**: Interactive Bootstrap modal buttons let the user inspect each category separately.

---

## 9. Features

- Interactive symptom selection (checkbox list synchronized with text input)
- Supports all 132 symptom features from `Training.csv`
- Single-model inference using the pre-trained Linear SVC (`models/svc.pkl`)
- Disease detail modals:
  - Predicted Disease
  - Description
  - Precautions
  - Medications
  - Workouts
  - Diets
- Dedicated `/about` and `/contact` pages
- Portable relative file paths using `pathlib`

---

## 10. Project Folder Structure

```text
MedInsights/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── models/
│   └── svc.pkl
├── datasets/
│   ├── Training.csv
│   ├── symtoms_df.csv
│   ├── precautions_df.csv
│   ├── workout_df.csv
│   ├── description.csv
│   ├── medications.csv
│   └── diets.csv
├── templates/
│   ├── index.html
│   ├── about.html
│   └── contact.html
└── static/
    └── images/
        └── medinsights logo.png
```

---

## 11. Installation Instructions

1. **Clone the repository**

   ```bash
   git clone https://github.com/Doro17/MedInsights.git
   cd MedInsights
   ```

2. **Create and activate a virtual environment** (Python 3.12 recommended)

   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # macOS / Linux:
   source .venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

> **Compatibility Note:** `models/svc.pkl` was serialized with `scikit-learn==1.3.2`. Using `scikit-learn==1.3.2` (as pinned in `requirements.txt`) ensures clean deserialization without `InconsistentVersionWarning`.

---

## 12. How to Run the Application

1. Start the Flask server from the project root:

   ```bash
   python app.py
   ```

2. Open your browser and navigate to:

   ```text
   http://127.0.0.1:5000/
   ```

3. Select or type symptoms (for example: `itching, skin_rash, nodal_skin_eruptions`) and click **Predict**.

---

## 13. Limitations

- **Limited Disease & Symptom Scope**: Predictions are restricted to the 41 diseases and 132 exact symptom feature names present in `Training.csv`.
- **Checkbox Subset in UI**: The scrollable checkbox list displays 58 common symptoms; the remaining symptoms from the 132-feature vocabulary must be typed using their exact underscore-separated names (e.g., `dischromic _patches`, `yellow_crust_ooze`).
- **Binary Symptom Representation**: Symptoms are encoded only as present (`1`) or absent (`0`), without capturing symptom severity, duration, patient age, medical history, or lab results.
- **No Clinical Evaluation**: No clinical validation, benchmark accuracy claims, or diagnostic guarantees are provided.

---

## 14. Disclaimer

**MedInsights is strictly an academic and educational machine learning project.** It is **not** a clinically validated diagnostic system, medical device, or substitute for professional healthcare advice. Do not use predictions, medications, diets, or workout outputs from this application to self-diagnose or treat any medical condition. Always consult a qualified physician or healthcare provider regarding medical concerns.
