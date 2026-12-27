# System Architecture

## 1. Introduction

The proposed system is designed to analyse crime records and identify areas where crime incidents occur more frequently.

It will combine historical crime data with external information such as weather conditions, holidays, and festivals. Machine learning and spatial analysis techniques will then be used to study crime patterns and predict possible hotspots.

The system is divided into different modules so that each part can handle a specific task.

## 2. Main Components

### 2.1 Data Collection Module

This module will be responsible for collecting the data required for the project.

The planned data sources include:

- Historical crime records from NCRB.
- Weather information from IMD.
- Public holiday and festival information.
- Geographical information from Bharat Maps (NIC).

### 2.2 Data Preprocessing Module

The collected data may contain missing values, duplicate entries, or inconsistent formats.

This module will handle data cleaning, formatting, and combining different datasets so they can be used for further analysis.

**Tools:** Python, Pandas, NumPy.

### 2.3 Spatial Analysis Module

This module will focus on the geographical distribution of crime incidents.

Uber H3 will be used to divide geographical areas into hexagonal cells. Crime incidents will be grouped into these cells to study crime density and identify areas with higher incident counts.

**Tools:** Uber H3, GeoPandas.

### 2.4 Prediction Module

This module will use a Random Forest Classifier to predict hotspot risk based on the selected input features.

The model will consider relevant crime, geographical, temporal, and external factors.

**Tool:** Scikit-learn.

### 2.5 Explainability Module

This module will use SHAP to understand the predictions made by the machine learning model.

It will help identify which input features have contributed to a particular hotspot prediction.

**Tool:** SHAP.

### 2.6 Visualization Module

The final module will present the analysis and prediction results through an interactive dashboard.

Users will be able to explore crime patterns, view geographical hotspots, and examine different crime categories.

**Tools:** Streamlit, Folium, Plotly.

## 3. Proposed System Workflow

The overall workflow of the system is planned as follows:

1. Collect historical crime data and external information.
2. Clean and preprocess the collected datasets.
3. Combine relevant external factors with crime records.
4. Map crime incidents into H3 geographical cells.
5. Analyse crime patterns across different categories and time periods.
6. Train the Random Forest model for hotspot risk prediction.
7. Use SHAP to understand the model's predictions.
8. Display the results through an interactive dashboard.

## 4. Architecture Summary

| Module | Main Responsibility | Proposed Tools |
|---|---|---|
| Data Collection | Collect crime and external data | NCRB, IMD, APIs |
| Preprocessing | Clean and combine datasets | Pandas, NumPy |
| Spatial Analysis | Group crimes geographically | H3, GeoPandas |
| Prediction | Predict hotspot risk | Random Forest |
| Explainability | Explain model predictions | SHAP |
| Visualization | Display analysis results | Streamlit, Folium, Plotly |

## 5. Expected Outcome

The proposed architecture aims to bring data collection, preprocessing, spatial analysis, machine learning, and visualization together in one system.

It is expected to make crime patterns easier to study and help users understand which geographical areas may require more attention.

## 6. Current Status

This architecture represents the proposed design of the project. Actual development and integration of the modules will be carried out in the upcoming project phases.
