# DBTT-ML-Project
Machine Learning Model to Predict Ductile-to-Brittle Transition Temperature (DBTT)
=================================================================================

This repository contains a machine learning project that predicts the Ductile-to-Brittle Transition Temperature (DBTT) of steels using chemical composition and heat-treatment parameters. The entire project was executed on Google Colab and uses a synthetically generated dataset that reflects realistic metallurgical behavior.

Google Colab Notebook:
----------------------
Access the full project here:
<https://colab.research.google.com/drive/1K3-4S-G0MK6rZ4SfcXwgex1yvpx5qXaE#scrollTo=pP6qkV6l1YOT>

Overview:
---------
DBTT is a key property in steels used for:
- Cryogenic engineering
- Pressure vessels and pipelines
- Shipbuilding and naval structures
- Low-temperature environments

Traditional DBTT testing using Charpy impact tests is expensive and time-consuming. This project demonstrates how machine learning can estimate DBTT using material properties.

Objectives:
-----------
- Generate a realistic synthetic dataset for DBTT prediction
- Train multiple ML models (Linear Regression, Random Forest, XGBoost)
- Evaluate and compare model performance
- Visualize feature importance and prediction accuracy
- Build a reproducible DBTT prediction workflow

Dataset Description:
--------------------
The dataset contains ~500 samples with the following features:

- C (%): Carbon content  
- Mn (%): Manganese content  
- Cr (%): Chromium content  
- Ni (%): Nickel content  
- Mo (%): Molybdenum content  
- Grain Size (μm)  
- Tempering Temperature (°C)  
- Tempering Time (minutes)  
- DBTT (°C): Target variable  

Metallurgical rules applied during data generation:
- Increasing Ni lowers DBTT  
- Higher C increases DBTT  
- Finer grain size lowers DBTT  
- Higher tempering temperature increases DBTT  
- Mn and Cr have moderate DBTT-lowering effects  

Workflow:
---------
1. Data Generation  
2. Pre-Processing (cleaning, scaling, splitting)  
3. Model Training  
4. Evaluation using MAE, RMSE, R²  
5. Visualization and comparison  

Models Used:
------------
- Linear Regression  
- Random Forest Regressor  
- XGBoost Regressor  

Results Summary:
----------------
Random Forest delivered the best performance.

Model | RMSE | MAE | R²  
------|------|------|------  
Linear Regression | Moderate | Moderate | ~0.70  
XGBoost | Lower | Low | ~0.91  
Random Forest | Lowest | Lowest | ~0.92 (Best)  

Technologies Used:
------------------
- Python  
- NumPy  
- Pandas  
- Scikit-Learn  
- Matplotlib  
- Seaborn  
- XGBoost  
- Google Colab  

Repository Structure:
---------------------
DBTT-ML-Project/
│
├── dbtt_model.ipynb        # Colab notebook  
├── dataset.csv             # Synthetic dataset  
├── README.txt              # Documentation  
└── requirements.txt        # Dependencies  

How to Run:
-----------
Option 1 — Google Colab (Recommended)
- Upload the notebook to Colab
- Upload dataset.csv (or regenerate it in the notebook)
- Run all cells sequentially

Option 2 — Local Setup
1. Clone repository:
   git clone https://github.com/<https://github.com/DebojyotiJU>/DBTT-ML-Project.git

2. Install dependencies:
   pip install -r requirements.txt

3. Run notebook:
   jupyter notebook dbtt_model.ipynb

Future Improvements:
--------------------
- Add microstructure-based ML using image data  
- Integrate ANN-based regression models  
- Calibrate with real Charpy datasets  
- Deploy as a Streamlit web application  
- Add Bayesian optimization for heat-treatment prediction  

Author:
-------
Debojyoti Singha  
Metallurgical & Materials Engineering  
Jadavpur University  

If you find this project useful, please consider starring the repository on GitHub.
