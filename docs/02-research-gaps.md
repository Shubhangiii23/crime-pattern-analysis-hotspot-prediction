# Research Gaps Identification

## 1. Introduction

The literature survey conducted for the project helped us understand existing approaches to crime pattern analysis and hotspot prediction.

Although various machine learning and deep learning techniques have been explored for crime prediction, certain limitations remain in the areas of external factor integration, prediction explainability, and category-specific spatial analysis.

Based on the reviewed research papers, the following research gaps have been identified.

## 2. Identified Research Gaps

### Research Gap 1: Limited Integration of External Factors

**Observation:**

Crime patterns may be influenced by several external factors, including weather conditions, public holidays, and festivals. However, these factors are not consistently incorporated into crime prediction approaches.

**Identified Gap:**

There is a need to explore how external contextual factors can be integrated with historical crime records to improve the understanding of crime patterns.

**Proposed Approach:**

The project proposes combining historical crime data with weather information, holiday calendars, and festival data using Python-based data processing techniques.

**Proposed Technologies:**
- Pandas
- NumPy
- Python
- External data sources and APIs

### Research Gap 2: Lack of Explainability in Crime Hotspot Predictions

**Observation:**

Machine learning models can identify patterns and generate predictions, but understanding why a particular geographical region is classified as a potential hotspot can be challenging.

**Identified Gap:**

There is a need for interpretable crime hotspot prediction approaches that provide insights into the factors influencing model predictions.

**Proposed Approach:**

The project proposes using a Random Forest Classifier for hotspot risk prediction and SHAP (SHapley Additive exPlanations) to interpret model outputs and understand feature contributions.

**Proposed Technologies:**
- Scikit-learn
- Random Forest Classifier
- SHAP

### Research Gap 3: Limited Category-Specific Crime Analysis

**Observation:**

Different crime categories may exhibit different geographical distributions and temporal patterns. Analysing only overall crime frequency may overlook these differences.

**Identified Gap:**

There is a need to explore crime hotspots at a category-specific level to better understand the spatial distribution of different types of criminal activities.

**Proposed Approach:**

The project proposes using Uber H3 hexagonal indexing to divide geographical regions into smaller cells and analyse different crime categories independently.

**Proposed Technologies:**
- Uber H3
- GeoPandas
- Folium
- Plotly

## 3. Mapping Research Gaps to Proposed Solutions

| Research Gap | Proposed Solution |
|---|---|
| Limited external factor integration | Integration of weather, holidays, and festivals |
| Lack of explainability | Random Forest with SHAP |
| Limited category-specific analysis | H3-based spatial crime categorisation |

## 4. Expected Contribution

The proposed project aims to address these research gaps through an integrated framework combining contextual data integration, explainable machine learning, and category-specific spatial analysis.

The effectiveness of these approaches will be investigated during the implementation and evaluation phases.

## 5. Conclusion

The literature survey provided the foundation for identifying the limitations of existing approaches and formulating the proposed project methodology.

These research gaps will guide the subsequent development and experimentation stages of the project.
