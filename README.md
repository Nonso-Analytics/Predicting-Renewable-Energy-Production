# Predicting Renewable Energy Production

## Competition Result
This repository contains the solution that earned me **2nd Runner-Up** in a **[DataCamp Data Science competition](https://app.datacamp.com/learn/competitions/powering-the-future-ds?activeTab=competition-overview)**, with **slight modifications and improvements** made after the competition.

---

## Problem Statement
Accurate prediction of renewable energy production is essential for energy planning, grid stability, and sustainable development. Renewable energy sources such as **solar, wind, hydro, and biomass** are influenced by complex environmental and systemic factors.

This project focuses on building a robust **machine learning model** to predict renewable energy production by leveraging historical, country-level data and advanced feature engineering techniques.

---

## Dataset Description
The dataset consists of **country-level renewable energy data**, covering multiple renewable sources and related indicators.

**Dataset highlights:**
- Multiple renewable energy sources (Solar, Wind, Hydro, Biomass)
- Numerical features representing production, capacity, and derived indicators
- Target variable representing renewable energy output

The data was split into training and test sets to evaluate generalization performance.

---

## Exploratory Data Analysis (EDA)

Exploratory Data Analysis (EDA) was performed to understand the dataset, identify patterns, and prepare the data for modeling.
<img width="989" height="574" alt="ProductionByCountryAndEnergyType" src="https://github.com/user-attachments/assets/1751297a-8fc9-4434-a0d7-6af807072638" />

### Distribution Analysis
<img width="1489" height="989" alt="Production Plots" src="https://github.com/user-attachments/assets/93c181fd-f4a0-4d8b-a85c-0d69c7107291" />

Histograms and density plots were used to examine the distribution of:
- Renewable energy output  
- Climatic variables (temperature, wind speed, solar radiation)  
- Environmental and economic indicators  


### Correlation Analysis
<img width="2006" height="1790" alt="CorrelationBeforeFeatureEng" src="https://github.com/user-attachments/assets/5d8a31dc-edbb-4b93-a665-44b0cd377b1c" />

A correlation heatmap was generated to analyze relationships between numerical variables.
This helped to:
- Detect multicollinearity  
- Identify highly correlated features  
- Guide feature selection and engineering  


### Categorical and Comparative Analysis

Bar charts and grouped bar charts were created to compare renewable energy production across:
- Regions  
- Energy source categories  
- Economic and environmental groupings  
<img width="1589" height="1180" alt="Global Renewable Energy Analysis" src="https://github.com/user-attachments/assets/a27fc806-afcd-44c2-b36b-5d7db61efab8" />
These charts reveal differences in energy production across categories.



---

## Feature Engineering
Feature engineering was a key contributor to the model’s strong performance.

Key techniques include:
- Aggregation of renewable sources to capture total production patterns
- Ratio and interaction features to reflect real-world energy dynamics
- Dimensionality reduction using **PCA** to reduce multicollinearity
- **Recursive Feature Elimination with Cross-Validation (RFECV)** to select the most predictive features

These steps helped extract meaningful signal beyond raw input variables.

---

## Modeling Approach
The modeling pipeline includes:
- Baseline models for comparison
- **ElasticNet regression** for regularization and interpretability
- Cross-validation to ensure robust performance
- PCA + RFECV for optimal feature selection
- Final model training on selected features only

---
## Feature Importance Analysis

After training the model, feature importance chart was generated to rank predictors based on their impact on renewable energy output.
 <img width="890" height="468" alt="FeatureImportance" src="https://github.com/user-attachments/assets/e044a975-bc26-4d2e-9962-4717e4bbef28" />

---
## Evaluation Metrics
Model performance was evaluated using:
- **Root Mean Squared Error (RMSE)** on training data
- **Cross-validation RMSE**
- **Test RMSE** to assess generalization

Consistent performance across these metrics indicates strong model robustness.

---

## Future Improvements
- Incorporate weather and climate variables
- Experiment with ensemble models (XGBoost, LightGBM)
- Deploy as an API or interactive dashboard

---
## How to Run the Project

### Clone the Repository
```bash
git clone https://github.com/nonso-analytics/predicting-renewable-energy.git
cd predicting-renewable-energy

