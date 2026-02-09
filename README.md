# 📊 Data Generation using Modelling and Simulation for Machine Learning  
**Roll Number:** 102353017  

---

## 📌 Submission Details
- **Platform used:** Google Colab  
- **Submission type:** GitHub repository link  
- **Notebook:** data_generation_simulation_ml_102353017.ipynb  

---

## 📖 Project Description
This project demonstrates **data generation using modelling and simulation** and evaluates the performance of multiple **machine learning regression models** on the generated data. The objective is to simulate data, study parameters, generate multiple simulations, and compare machine learning models using appropriate evaluation metrics and visualizations.

The complete solution is implemented in **Google Colab** and uploaded to **GitHub** as required.

---

## 🛠 Simulation Tool / Library Used
- **Library:** scikit-learn  
- **Simulator:** `sklearn.datasets.make_regression`

This simulator generates **synthetic numerical regression data** using a statistical model with configurable parameters such as noise, number of features, and number of samples.

---

## ⚙️ Installation and Exploration
- The simulator is part of the **scikit-learn** library.
- Google Colab provides scikit-learn by default, so no manual installation is required.
- The simulator was explored by varying parameters and observing the generated output across multiple simulations.

---

## 🔬 Methodology

### 1️⃣ Parameter Study and Bounds
The following parameters were identified and studied:

| Parameter | Lower Bound | Upper Bound |
|---------|------------|------------|
| Noise | 5 | 30 |
| Number of features | Fixed | 5 |
| Samples per simulation | Fixed | 50 |
| Number of simulations | Fixed | 1000 |

---

### 2️⃣ Data Generation using Simulation
- **1000 independent simulations** were performed.
- For each simulation:
  - A random noise value was generated within the defined bounds.
  - Synthetic regression data was generated using the simulator.
- Data from all simulations was combined into a single dataset for analysis.

This ensures true **simulation-based data generation**.

---

### 3️⃣ Train-Test Split
- The generated dataset was split into:
  - **80% training data**
  - **20% testing data**

---

### 4️⃣ Machine Learning Models Used
A total of **7 machine learning regression models** were trained and evaluated:

1. Linear Regression  
2. Ridge Regression  
3. Lasso Regression  
4. Decision Tree Regressor  
5. Random Forest Regressor  
6. Gradient Boosting Regressor  
7. Support Vector Regressor (SVR)

---

### 5️⃣ Evaluation Metrics
Each model was evaluated using:
- **Mean Squared Error (MSE)**
- **R² Score**

---

## 📈 Results and Analysis

### 📋 Result Table
A comparison table was generated containing:
- Model name
- Mean Squared Error
- R² Score

The table was sorted based on **R² Score** to identify the best-performing model.

---

### 🏆 Best Model
- The model with the **highest R² Score** was selected as the best model.
- **Lasso Regression** performed best due to its regularization capability, which improves generalization across multiple noisy simulations.

---

## 📊 Result Graphs
The following graphs were generated and analyzed:

1. **R² Score Comparison Bar Chart**  
   - Compares predictive performance of all models.

2. **Mean Squared Error Comparison Bar Chart**  
   - Shows error differences among models.

3. **Actual vs Predicted Values (Best Model)**  
   - Visual comparison of predicted and actual values.

4. **Residual Plot (Best Model)**  
   - Helps analyze prediction errors and model fit.

5. **Distribution of Simulated Target Values**  
   - Shows the spread and diversity of generated data.

These graphs validate both **data quality** and **model performance**.

---

## 🖼 Screenshots
<img width="682" height="283" alt="image" src="https://github.com/user-attachments/assets/83282200-1e54-468d-9ec6-d2b65c6622b3" />
<img width="541" height="543" alt="image" src="https://github.com/user-attachments/assets/abc0673e-b8a1-4ef9-999d-348e20e5ee5b" />
<img width="570" height="540" alt="image" src="https://github.com/user-attachments/assets/06aa4591-17d1-4ea8-b8d2-2b3ddd322a25" />

---

## 📁 Project Structure

```
Data-Generation-Simulation-ML-102353017/
│
├── data_generation_simulation_ml_102353017.ipynb
├── README.md
```

---

## ☁️ Google Colab
The complete project was implemented in **Google Colab**, ensuring reproducibility and ease of execution.

---

## 🔗 GitHub Submission
The complete solution has been uploaded to GitHub, and the **GitHub repository link** is submitted as required.

---

## ✅ Conclusion
This project successfully demonstrates:
- Data generation using modelling and simulation
- Parameter exploration with defined bounds
- Execution of 1000 simulations
- Comparison of multiple machine learning models
- Identification of the best-performing model using metrics and graphs

All assignment requirements have been fully satisfied.
