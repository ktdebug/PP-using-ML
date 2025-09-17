# PP-using-ML
Pore Pressure Estimation from Well Logs  

This repository demonstrates **pore pressure prediction** using both **traditional geophysical methods** and **machine learning (ML)**.  

---
Pore pressure is the pressure of fluids within the rock pores.  
Estimating it is critical in:   Preventing **well blowouts & drilling hazards**  , Designing safe **mud weight windows** ,  Understanding **reservoir quality and sealing capacity**  

---

##  Methods  

###  1. Bower’s Method (1985)  
Bower proposed that pore pressure can be estimated from **sonic velocity deviation** from a normal compaction trend (NCT).  

**Formula:**  
$$\[\sigma_v - PP = \left(\frac{V - V_o}{a}\right)^{1/b}\]$$
Where:
- $$\(V\)$$: Observed velocity.
- $$\(V_o\)$$: Velocity at the seafloor.
- $$\(a\)$$ and $$\(b\)$$: Fitting parameters (calculated from data).

---

###  2. Eaton’s Method (1972)  
Eaton’s equation relates pore pressure to observed velocity compared with normal velocity.  
- **Formula**:
$$\[PP_{\text{eaton}} = \sigma_v - (\sigma_v - P_h) \cdot \left(\frac{DT_n}{DT}\right)^3\]$$
Where:
- $$\(P_h\)$$: Hydrostatic pressure (pressure from seawater above).
- $$\(DT_n\)$$: Sonic travel time in a low-permeability, normally compacted zone.
- $$\(DT\)$$: Observed sonic travel time in the target zone.


---
###  Machine Learning Approaches  
To overcome empirical method limitations ML models are used:  Random Forest (RF), Extreme Gradient Boosting (XGB),Bagging Regressor
---
**Workflow:**  
1. **Data Preprocessing** – Handle missing values, outliers, and normalize logs (Sonic, Density, GR, Resistivity).  
2. **Train–Test Split** – Divide dataset (e.g., 70% training, 30% testing) to check model generalization.  
3. **Model Training** – Fit models such as Random Forest (RF), Extreme Gradient Boosting (XGB), or Bagging Regressor.  
4. **Hyperparameter Tuning** – Optimize model parameters using Grid Search, Random Search, or Bayesian Optimization.  
5. **Evaluation** – Compare performance using metrics like R², RMSE, and MAE.  
6. **Prediction** – Apply trained model to blind wells or depth intervals for pore pressure estimation.  

This approach enables data-driven pore pressure prediction beyond traditional empirical methods.


