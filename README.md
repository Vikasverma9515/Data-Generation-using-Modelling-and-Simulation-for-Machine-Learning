# Data Generation using Modelling and Simulation for Machine Learning

**Author:** Vikas Verma  
**Roll no:** 102303451  
**Subject:** Predictive Analysis  

---

# 🔹 Simulation Tool
**SimPy** – a Python-based discrete-event simulation framework used to model and analyze queueing systems.

---

# 🔹 Problem Description
Real-world data is often limited, expensive, or unavailable for training machine learning models.  
To address this challenge, a queueing system was simulated using SimPy to model customer arrivals and service behavior.  
The objective of this project is to generate synthetic data through simulation and evaluate how effectively it can be used to train machine learning models.

---

# 🔹 Simulation Parameters
The simulation was executed using the following parameter ranges:

- **Arrival rate:** 1–10 customers per minute  
- **Service rate:** 2–15 customers per minute  
- **Simulation time:** 50–200 minutes  

---

# 🔹 Data Generation
- A total of **1000 simulations** were performed.
- For each simulation, parameters were randomly sampled within the defined ranges.
- The simulation produced system performance metrics such as:
  - Queue length
  - Waiting time
  - System utilization
- The generated dataset was then used as input for machine learning models.

---

# 🔹 Machine Learning Models Used
The following regression models were trained and evaluated on the simulated dataset:

- Linear Regression  
- Decision Tree Regressor  
- Random Forest Regressor  
- Support Vector Regression (SVR)  
- K-Nearest Neighbors (KNN)  

---

# 🔹 Evaluation Metrics
Model performance was evaluated using standard regression metrics:

- **Mean Squared Error (MSE)**
- **R² Score**

---

# 🔹 Results
Among all the evaluated models, the **Random Forest Regressor** achieved the best predictive performance.  
This indicates its strong ability to capture non-linear relationships present in simulation-generated data.

---

# 🔹 Conclusion
This project demonstrates that **simulation-based data generation using SimPy** is an effective approach when real-world data is unavailable or insufficient.  
The results show that machine learning models trained on simulated data can achieve meaningful predictive performance, making modelling and simulation a valuable tool in predictive analytics.

---

# 🔹 Files in Repository
- `SimpyDataGeneration.ipynb` – Google Colab notebook containing the complete simulation, data generation, and machine learning workflow  
- `README.md` – Project description, methodology, and results
