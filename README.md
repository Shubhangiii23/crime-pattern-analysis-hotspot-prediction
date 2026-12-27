
# Crime Pattern Analysis & Hotspot Prediction

<p align="center">
  A Data Science Project focused on analysing historical crime patterns and predicting potential crime hotspots using Machine Learning and Explainable AI.
</p>

---

## 📌 Project Overview

Crime Pattern Analysis & Hotspot Prediction is a proposed data-driven system that aims to analyse historical crime records to understand where crimes occur, when they occur, and which categories of crimes are more common.

The project proposes using data analytics, machine learning, spatial analysis, and explainable AI techniques to identify crime patterns, predict potential future hotspots, and visualize crime-prone areas through interactive maps and dashboards.

The system is intended to support police departments and public-safety analysts in crime trend monitoring, hotspot visualization, and patrol planning.

## 🎯 Problem Statement

Increasing crime incidents make it difficult for police departments to identify crime-prone areas and understand changing crime patterns.

Different categories of crimes occur in different geographical locations and time periods. Identifying these patterns and determining which areas require more attention can be challenging.

This project proposes a data-driven approach to analyse historical crime records, identify geographical crime patterns, and predict areas with potentially higher future crime activity.

## 🔍 Identified Research Gaps

Based on the literature survey, three major research gaps have been identified:

1. **Limited Consideration of External Factors**

   Existing crime prediction approaches do not fully explore the influence of weather conditions, holidays, and festivals on crime patterns.

2. **Lack of Explainability in Hotspot Predictions**

   Existing systems may identify hotspots without clearly explaining the factors responsible for individual predictions.

3. **Lack of Proper Crime Categorisation**

   Overall crime frequency is often prioritised without sufficiently analysing individual crime categories across geographical areas and time periods.

## 🎯 Project Objectives

- Integrate external factors with historical crime data using Pandas.
- Develop explainable crime hotspot predictions using a Random Forest Classifier and SHAP.
- Analyse different crime categories independently across geographical areas and time periods.
- Identify and visualize category-specific crime hotspots using spatial analysis.

## 💡 Proposed Methodology

The proposed system consists of three major components:

### 1. External Factor Integration

- Collect weather, holiday, and festival information.
- Combine external factors with historical crime records.
- Perform data cleaning and feature engineering.

**Proposed technologies:** Python, Requests/API, Pandas, NumPy.

### 2. Explainable Crime Predictions

- Train a Random Forest Classifier.
- Predict hotspot risk for geographical cells based on selected dates and times.
- Apply SHAP to explain the factors contributing to individual predictions.

**Proposed technologies:** Scikit-learn, Random Forest, SHAP.

### 3. Crime Categories and Hotspot Visualization

- Map crime incidents into Uber H3 hexagonal cells.
- Analyse different crime categories separately.
- Identify and visualize category-specific hotspots.

**Proposed technologies:** Uber H3, GeoPandas, Pandas, Folium, Streamlit, Plotly.

## 🏗️ Proposed System Architecture

The proposed architecture consists of four major stages:

1. **Crime Ingestion:** Collection of historical crime records and external factors.
2. **Data Preprocessing:** Cleaning, organizing, merging datasets, and handling missing values.
3. **Spatial Analytics:** H3-based geographical mapping, category-wise analysis, and Random Forest hotspot prediction.
4. **Visualization:** Interactive dashboard displaying crime hotspots and predicted risk levels.

### Overall Workflow

Crime Data + External Factors → Data Preprocessing → Random Forest → Model Evaluation → SHAP → Hotspot Visualization

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Explainable AI | SHAP |
| Spatial Analysis | Uber H3, GeoPandas |
| Visualization | Folium, Plotly |
| Dashboard | Streamlit |
| Data Storage | CSV / SQLite |
| Development Environment | VS Code |

## 📂 Proposed Data Sources

The following sources have been identified for the project:

- National Crime Records Bureau (NCRB)
- India Meteorological Department (IMD)
- Government Festival Calendar
- Bharat Maps (NIC)

Dataset availability, format, and suitability will be evaluated during the data collection phase.

## 📊 Current Project Status

**Phase: Research and Planning**

The current academic phase focuses on understanding the problem, studying existing research, identifying research gaps, and proposing a suitable methodology.

Completed work:

- Literature survey of three research papers.
- Identification of existing system limitations.
- Formulation of project objectives.
- Proposed solution and methodology.
- Preliminary system architecture.
- Identification of technologies and potential data sources.
- Semester-wise project roadmap.

Implementation and model development have not yet started.

## 🚀 Future Development Plan

The following activities are planned for upcoming project phases:

- Dataset identification and collection.
- Data cleaning and preprocessing.
- Feature engineering and external factor integration.
- Random Forest model development.
- SHAP-based explainability.
- H3-based spatial hotspot analysis.
- Interactive Streamlit dashboard development.
- Model evaluation, testing, and deployment.

## 📚 References

1. S. Bose et al., "An Explainable AI Framework for Spatial Hotspot Detection and Temporal Forecasting of Urban Crime," 2026. [Springer](https://link.springer.com/article/10.1007/s44163-026-02388-5)

2. N. Shahmoradi et al., "Hybrid ST-ResNet and LSTM Approach for Precise Crime Hotspot Prediction," Scientific Reports, 2025. [Nature](https://www.nature.com/articles/s41598-025-24559-7)

3. E. Cesario, M. Lindia, and G. Vinci, "Multi-Density Crime Predictor: An Approach to Forecast Criminal Activities in Multi-Density Crime Hotspots," Journal of Big Data, 2024. [Springer](https://link.springer.com/article/10.1186/s40537-024-00935-4)

## 👥 Project Team

B.Tech – Computer Science and Engineering (Data Science)

- Sameena Rubab
- Shubhangi Sahu
- Zainab Hussain
- Sarang Krishna

---

**Note:** This repository will be progressively updated throughout the academic project journey, from research and planning to implementation, testing, and deployment.
