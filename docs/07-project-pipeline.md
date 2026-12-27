# Project Pipeline

## 1. Introduction

The project pipeline describes the planned sequence of steps through which crime-related data will be collected, processed, analysed, and used to identify potential crime hotspots.

At the current research stage, this pipeline represents the proposed workflow. The actual implementation will be carried out in later project phases.

## 2. Proposed Workflow

### Step 1: Data Collection

Collect relevant historical crime records and supporting information, such as weather conditions, public holidays, festivals, and geographical data.

The availability, reliability, and suitability of these data sources will be checked before implementation.

### Step 2: Data Preprocessing

Prepare the collected data by handling missing values, removing duplicates, correcting inconsistencies, and converting data into a suitable format for analysis.

### Step 3: Exploratory Data Analysis

Study the available data to understand crime patterns, including:

- Changes in crime over time.
- Frequently reported crime categories.
- Differences in crime patterns across geographical areas.
- Possible relationships between crime and external factors.

### Step 4: Geographical Analysis

Analyse the geographical distribution of crime records.

The proposed approach may use Uber H3 and GeoPandas to divide locations into geographical areas and study crime concentration across them.

### Step 5: Feature Engineering and Model Development

Prepare relevant features from the processed data and explore a machine learning approach for predicting crime hotspot risk.

Random Forest is the proposed starting model. Its suitability will be evaluated during implementation.

### Step 6: Model Explainability

Explore SHAP to understand which input features contribute to the model's predictions.

This step is intended to make the prediction process easier to interpret.

### Step 7: Model Evaluation

Evaluate the model using suitable performance measures, such as precision, recall, F1-score, accuracy, and a confusion matrix.

The evaluation approach will also consider the possibility of imbalanced crime data.

### Step 8: Dashboard and Visualization

In a later development phase, the results may be presented through a dashboard using Streamlit and visualization tools such as Folium and Plotly.

The dashboard is intended to help users explore geographical crime patterns and predicted hotspot risk.

## 3. Expected Output

The proposed system is expected to identify geographical areas with different levels of crime hotspot risk and present the results in an understandable visual format.

The final output and prediction capabilities will depend on the data available and the results obtained during implementation.

## 4. Current Status

This document describes a proposed project pipeline for the research and planning phase.

Data collection, preprocessing, model development, evaluation, and dashboard development have not yet been implemented. These activities are planned for future project phases.
