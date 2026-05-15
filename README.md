# 🏥 Medical Insurance Cost Prediction: ML Regression Pipeline

## Project Overview
This project delivers a comprehensive Machine Learning solution to estimate medical insurance charges based on individual health and demographic factors. It automates the regression workflow, from data preprocessing to identifying the key drivers of insurance costs.

## Technical Highlights
* **Regression Comparison Suite:** Evaluated multiple algorithms, including Linear Regression, Polynomial Regression, and Random Forest, to ensure the most accurate cost estimation.
* **Feature Importance Analysis:** Utilized Random Forest insights to visualize which factors (like smoking status or BMI) have the greatest impact on insurance premiums.
* **Interactive Deployment:** A production-ready **Streamlit** application that allows users to get instant insurance quotes.
* **Smart Data Scaling:** Implemented robust feature scaling to handle varying data ranges for better model convergence.

## Model Performance & Results
The pipeline compares various regression models using R-squared and error metrics. The **Random Forest Regressor** provided the best fit for the data:

| Model | Status |
| :--- | :---: |
| **Random Forest** | **Best Performer** |
| **Polynomial Regression** | **Strong Fit** |
| **Linear Regression** | **Baseline** |

> **Key Insight:** Smoking status and Age were identified as the primary predictors of higher medical charges in the dataset.

## Environment & Requirements
* **Python Version:** 3.10.x
* **Core Libraries:** `scikit-learn`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `streamlit`.

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Mohamed1dHesham/ML-Regression-Pipeline.git
   cd ML-Regression-Pipeline

2. **Install Dependencies:**

    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn streamlit
    
🏃 How to Run
1. Training & Analysis
To explore the model training process and feature importance graphs, open:

    ```bash
    jupyter notebook insurance_regression_models.ipynb
    ```
2. Launch the Predictor App
To start the interactive web interface, run:

    ```bash
    streamlit run app.py
    ```
### 1. AI Prediction Dashboard (Streamlit)
The application provides a sleek, user-friendly interface where users can manually input health and demographic data. 
* **Real-time Prediction:** As soon as the "Predict" button is clicked, the backend processes the data through the optimized Random Forest Regressor to provide an instant cost estimation.
* **Input Validation:** The UI ensures that all personal and health-related inputs are within valid ranges before processing.

![Data Insights](Screenshot_2026-05-14_224953.png)

![Data Insights](Screenshot_2026-05-14_225029.png)


### 2. Interactive Data Insights & History
Beyond single predictions, the system features an interactive data management section:
* **Dynamic Results Table:** An embedded interactive table that displays prediction history, allowing users to track and review previous insurance cost assessments.
* **Batch Processing Preview:** A specialized view for uploaded CSV files, where the system renders a data preview, giving the user a clear look at the records before and after cost prediction.
* **Data Visualization:** Integrated charts that visualize feature importance and correlations (e.g., BMI vs. Charges), making the impact of each factor easy to interpret at a glance.

![Data Insights](Screenshot_2026-05-14_225112.png)

![Data Insights](Screenshot_2026-05-14_225123.png)

![Data Insights](Screenshot_2026-05-14_225130.png)

⚖️ License
Licensed under the MIT License - see the [LICENSE](https://github.com/Mohamed1dHesham/ML-Regression-Pipeline/blob/main/LICENSE) file for details.

## 🎓 About
Developed by **Mohamed Hesham**, a Computer Science Student at **Modern Academy**. 
This project was completed as part of the **Summer Field Training (Internship)** requirements, focusing on the practical application of Machine Learning and Data Science in real-world scenarios.

* **Institution:** Modern Academy for Computer Science & Management Technology In Maadi.
* **Purpose:** Field Training Project (Summer 2025).
* **Focus:** End-to-End AI deployment and predictive analytics.
