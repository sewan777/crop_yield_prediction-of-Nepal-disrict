#  Crop Yield of Nepal Districts Using Machine Learning

## Abstract

This project investigates the application of machine learning and statistical models to forecast crop yields across various districts in Nepal. By leveraging multi-decade datasets from government and remote sensing sources, the study aims to develop accurate predictive models that help assess the impact of climate and urbanization on agriculture. Multiple models—including ARIMA, Gradient Boosting, Random Forest, SVR, Decision Trees, and Neural Networks—were implemented and evaluated.

---

## Dataset 
- **Sources:**  
  - Ministry of Agriculture and Livestock Development (Nepal)  
  - NASA POWER API (for weather data)

---
## Installation
###   1. Clone the repository
        git clone https://github.com/bigyanpiya/crop_yield-Nepal_district.git 
        
        cd crop_yield-Nepal_district

###   2. Set up the Conda environment
        conda create -n crop-yield python=3.10
        conda activate crop-yield

###   3. Install required dependencies
        pip install numpy pandas matplotlib seaborn scikit-learn tensorflow statsmodels notebook ipykernel

###   4. Register Jupyter kernel
        python -m ipykernel install --user --name=crop-yield --display-name "Python (crop-yield)"


## Models Implemented

| Model                      | R² Score       |
|---------------------------|----------------|
| Gradient Boosting Regressor | 0.88          |
| Neural Network (Keras)    | 0.76           |
| Random Forest Regressor   | 0.74           |
| Decision Tree Regressor   | 0.50           |
| Support Vector Regressor  | 0.077          |
| ARIMA (Time-Series Model) | Evaluated Qualitatively |

---

## Technologies Used

| Component     | Tools / Frameworks                  |
|---------------|-------------------------------------|
| Programming   | Python                              |
| Libraries     | Pandas, NumPy, Scikit-learn, Keras  |
| Visualization | Matplotlib, Seaborn                 |
| IDE           | Jupyter Notebook                    |
| Forecasting   | ARIMA via `statsmodels`             |

---


## Key Insights

- Gradient Boosting Regressor performed best across most districts.
- Neural networks offered high performance but required more resources.
- Time-series forecasting using ARIMA showed meaningful seasonal trends.

---


