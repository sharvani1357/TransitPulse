# Traffic Flow Anomaly Detection

Detect anomalies in network traffic using the Isolation Forest algorithm. The Streamlit app provides interactive visualizations, dataset stats, and export options.

## Live App

https://sharvani1357-transitpulse-app-nhzn9b.streamlit.app/


## Screenshot
<img width="2877" height="1625" alt="image" src="https://github.com/user-attachments/assets/9ead81e2-0e89-4b0f-8190-26b8fc846e28" />

## Features

- Upload a CSV file or use the sample dataset
- Adjustable contamination rate and number of trees
- 2D and 3D anomaly visualizations
- Summary statistics and feature variance analysis
- Export results and reports

## Project Structure

- app.py: Streamlit application
- embedded_system_network_security_dataset.csv: Sample dataset
- isolation_forest_model.pkl: Trained model artifact
- network_anomaly.ipynb: Exploration notebook

## Project Architecture

```mermaid
flowchart TD
    A["<b>TransitPulse</b><br/>Network Traffic Anomaly Detection Dashboard"]

    B["▤<br/><b>Data Input Layer</b><br/>CSV dataset / User-uploaded network traffic data<br/>Packet size, packet count, timing, ports, protocol information"]

    C["⚙<br/><b>Data Preprocessing Layer</b><br/>Pandas + NumPy + StandardScaler<br/>Convert Boolean values, handle missing values, remove label, scale features"]

    D["<b>Machine Learning Layer</b><br/><b>Isolation Forest</b><br/>Scikit-learn<br/>Random isolation trees → Path-length information → Anomaly score → Prediction"]

    E["<b>Application and Visualization Layer</b><br/><b>Streamlit Dashboard</b><br/>Matplotlib | Plotly<br/>Metrics, data preview, 2D/3D charts, anomaly details, downloads"]

    F["<b>End User: Network Analyst / SOC Analyst</b><br/>Review flagged records and investigate potential issues"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    style A fill:#f8f9fa,stroke:#d1d5db,color:#111827,stroke-width:1px
    style B fill:#ffffff,stroke:#d1d5db,color:#111827,stroke-width:1px
    style C fill:#ffffff,stroke:#d1d5db,color:#111827,stroke-width:1px
    style D fill:#ffffff,stroke:#d1d5db,color:#111827,stroke-width:1px
    style E fill:#ffffff,stroke:#d1d5db,color:#111827,stroke-width:1px
    style F fill:#ffffff,stroke:#16a34a,color:#111827,stroke-width:1.5px
```

## Requirements

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run Locally

```bash
streamlit run app.py
```

## Notes

- The app drops a column named `label` if present in the dataset.
- Boolean columns are converted to integers and missing values are filled with the column mean.
