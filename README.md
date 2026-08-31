# Energy-consumption-AEP-

#  AEP Smart Grid Load Forecasting: Advanced EDA & Hypothesis Testing

##  Executive Summary & Business Problem
In smart grid operations, electricity demand changes every single minute. Grid operators face a massive balancing challenge: **under-production** triggers catastrophic blackouts and grid failures, while **over-production** leads to massive financial waste and lost energy because electricity cannot be stored efficiently at scale.

This project delivers a deep-dive **Exploratory Data Analysis (EDA) and Feature Engineering pipeline** across 14 years of hourly energy consumption data (2004–2018) from **American Electric Power (AEP)**. The objective is to decode hidden consumption habits, isolate operational anomalies, and mathematically validate features to lay a flawless foundation for high-accuracy Predictive Forecasting Models.

---

##  Key Objectives Addressed
1. **Volatility Deciphering:** Quantifying daily, weekly, and seasonal demand fluctuations.
2. **Anomaly Isolation:** Separating standard grid behavior from extreme climate shocks and hidden industrial surges.
3. **Forecasting Readiness:** Feature engineering and statistical validation using autocorrelation modeling.

---

##  Tech Stack & Skills Demonstrated
* **Languages:** Python (Pandas, NumPy)
* **Visualization:** Seaborn, Matplotlib (Advanced GridSpec & Multi-Panel Dashboards)
* **Feature Engineering:** Automated US Federal Holidays API Mapping, Time-Series Lag Generation
* **Statistical Methods:** Hypothesis Testing, Outlier Detection, Autocorrelation Analysis ($R$)

---

##  Core Analytical Milestones & Key Findings

### 1. Outlier & Structural Spread Panel (Univariate Analysis)
We isolated extreme operational shocks from normal grid baseline activity using a synchronized Boxplot and Violin Plot dashboard.
* **The Normal Range:** The core operational data density sits tightly between **13,630 MW and 17,200 MW**.
* **Climate Shocks Isolated:** Massive upper outliers were captured stretching beyond **22,500 MW**, statistically identifying extreme weather events (severe heatwaves/polar vortex shocks) that forced emergency grid operations.
* **Grid Resilience:** The lower baseline safely holds at **9,581 MW**, proving the grid maintained minimum structural safety across 14 years without total collapse.

<img width="1360" height="475" alt="Screenshot 2026-06-23 161753" src="https://github.com/user-attachments/assets/23d95128-a598-4920-9525-b4e7ac376f1f" />


### 2. Temporal Variation Dashboard (Hypothesis 1 Testing)
We engineered a compact, non-scrolling multi-panel layout (2x2 custom grid) to track time-based volatility across Hours, Days, and Months.
* **The Daily M-Shape Curve:** Demand drops to its lowest at night (03:00–05:00), spikes sharply in the morning (08:00) due to commercial openings, drops slightly mid-day, and hits its absolute peak in the evening (18:00–21:00) driven by residential HVAC systems.
* **The Weekend Step-Down:** A systematic demand drop occurs on Saturdays and Sundays, capturing the macroeconomic footprint of commercial shutdowns.
* **Bimodal Seasonal Curve:** Clear winter heating peaks (January) and summer cooling peaks (July-August) were isolated, proving massive climate-driven seasonality.
* **Statistical Outcome:** **Null Hypothesis 1 (Demand is uniform) is completely REJECTED.** ### 3. Uncovering the Hidden 'Rebound Shock' (Hypothesis 3 Testing)
Using automated feature engineering with the `holidays` database, we tracked consumption behavior on the first working day immediately following a US Federal Holiday.
* **The Discovery:** While standard days follow regular habits, the morning hours (**07:00–09:00**) of a post-holiday working day experience a sudden **5% to 8% demand surge ('Rebound Shock')**.
* **Engineering Insight:** This captures the physical reality of heavy manufacturing industries simultaneously restarting cold machinery after a long holiday closure, pulling massive starting current from the grid.
* **Statistical Outcome:** **Alternative Hypothesis 3 is ACCEPTED.** Grid operators must dynamically buffer capacity for post-holiday mornings to prevent localized blackouts.

  <img width="1421" height="577" alt="Screenshot 2026-06-23 162751" src="https://github.com/user-attachments/assets/b0225604-c2e1-434b-a322-6abb1eeeef96" />


### 4. Macro Long-Term Trend & Economic Footprints
We evaluated the year-over-year macro consumption shifts from 2004 moving up to 2018.
* **The Efficiency Shift:** Despite population growth, the overall median load exhibits a steady **downward structural shift** by 2018. This proves the successful real-world impact of energy-efficient smart appliances (LEDs, star-rated HVAC systems) and grid optimization.
* **The 2008 Crash:** The dashboard clearly isolated a deep demand crash during **2008–2009**, capturing the exact impact of the Global Economic Recession on industrial power consumption.

### 5. Feature Readiness & Autocorrelation (Hypothesis 4 Testing)
Before deploying predictive algorithms, we statistically validated our lag features using a high-density Hexbin Plot mapping today's actual load (`AEP_MW`) against yesterday's load at the exact same hour (`Lag_1Day`).
* **The Outcome:** The plot revealed an **extremely strong positive correlation ($R \approx 0.85+$)** tightly aligned with the 1:1 perfect baseline.
* **Model Readiness:** This mathematically proves that the time-series is highly structured and repetitious. The engineered `Lag_1Day` feature is validated as the most powerful predictor for upcoming Machine Learning models (XGBoost/LightGBM).

---

##  Operational Impact for Grid Engineers
* **Cost Minimization:** Generators can optimize fuel consumption by dropping production during the Spring/Autumn "Comfort Deadbands" and late-night valleys.
* **Blackout Prevention:** Reserves can be dynamically scheduled to handle the aggressive **Evening Peak** and the newly discovered **Post-Holiday Rebound Shock**.
* **High Predictability:** The data is structurally robust, non-random, and fully prepared for deployment in predictive modeling.

---
*Developed as part of the Advanced Time-Series Analytics & Grid Optimization Initiative.*


##  Connect & Collaborate
If you are looking for a **Data Scientist** who loves translating heavy time-series infrastructure challenges into scalable predictive solutions,
let's connect!

Tejal Joshi

* **LinkedIn:** [https://www.linkedin.com/in/tejal-joshi-137b2b391/]

* **Email:** [tejaljoshi1212@gmail.com]
