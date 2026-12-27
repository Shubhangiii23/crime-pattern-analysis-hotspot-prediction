
# Proposed System Architecture

This diagram represents the planned architecture of the Crime Pattern Analysis and Hotspot Prediction system. It illustrates the proposed flow of data from collection to hotspot risk visualization.

```mermaid
flowchart TD
    A["Historical Crime Records"]
    B["External Contextual Data<br/>Weather, Holidays, Festivals"]
    C["Geographical Data"]

    A --> D["Data Collection and Integration"]
    B --> D
    C --> D

    D --> E["Data Preprocessing"]
    E --> F["Exploratory Data Analysis"]
    F --> G["Spatial Analysis<br/>Uber H3 and GeoPandas"]
    G --> H["Feature Engineering"]

    H --> I["Random Forest Model"]

    I --> J["Model Evaluation"]
    I --> K["SHAP Explainability"]

    J --> L["Results and Model Insights"]
    K --> L

    L --> M["Interactive Dashboard<br/>Streamlit, Folium and Plotly"]

    M --> N["Crime Pattern and Hotspot Risk Visualization"]
```

## Current Status

This architecture represents the proposed design of the system. The individual components and their integration will be developed and evaluated during subsequent implementation phases.
