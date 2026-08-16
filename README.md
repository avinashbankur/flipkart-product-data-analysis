# Flight Data Analysis

## Overview

This project analyzes airline flight delay and cancellation data using Python, Pandas, NumPy, Matplotlib, and Seaborn.

The notebook follows a structured workflow covering data understanding, data quality assessment, feature engineering, exploratory data analysis (EDA), visualization, KPI analysis, and interpretation of airline, airport, monthly, and delay-cause patterns.

## Objectives

- Understand the structure and quality of the airline delay dataset.
- Identify and handle missing values, duplicate records, and datatype issues.
- Calculate flight, delay, cancellation, and diversion metrics.
- Analyze delay causes such as carrier, weather, NAS, security, and late-aircraft delays.
- Compare airline and airport performance.
- Examine monthly trends in flight volume, delays, cancellations, and diversions.
- Create derived metrics such as delay rate, cancellation rate, and average delay.
- Present key findings through charts and a KPI dashboard.

## Data Cleaning

The notebook includes the following cleaning and preparation steps:

- Inspected dataset shape, columns, data types, and statistical summaries.
- Checked missing values and removed rows with missing values where appropriate.
- Checked for duplicated records.
- Converted selected numeric columns to integer datatype.
- Checked for invalid or negative values.
- Removed records where the number of arriving flights was zero.
- Converted numeric month values into month names.
- Created a `delay_cause` feature by aggregating the major delay-cause columns.

## Analysis Performed

### Airline Analysis
- Total flights by airline.
- Total delay minutes by airline.
- Delay rate by airline.
- Average delay per delayed flight.
- Cancellation rate by airline.

### Airport Analysis
- Total flights by airport.
- Total delay minutes by airport.
- Airport delay rate.
- Airport cancellation rate.
- Average delay per delayed flight.

### Monthly Analysis
- Monthly flight volume.
- Monthly delayed flights.
- Monthly delay minutes.
- Monthly cancellations.
- Monthly diversions.
- Monthly delay rate.

### Delay Cause Analysis
The project analyzes five major delay causes:

- Carrier delay
- Weather delay
- NAS delay
- Security delay
- Late aircraft delay

### Visualizations

The notebook contains multiple visualizations, including:

- Line charts
- Bar charts
- Pie charts
- Box plots
- Correlation heatmaps
- KPI summary tables

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
flight-data-analysis/
├── flight_analysis.ipynb
├── data/
│   └── Airline_Delay_Cause.csv
├── README.md
└── requirements.txt
```

## How to Run

1. Clone the repository.
2. Install the required Python packages.
3. Place the dataset in the expected `data/` location or update the dataset path in the notebook.
4. Open `flight_analysis.ipynb` in Jupyter Notebook or JupyterLab.
5. Run the cells from top to bottom.

Example installation:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## Key Outcome

The project provides a structured view of airline operational performance by combining data cleaning, feature engineering, statistical analysis, and visualization. It can be used as a portfolio example of practical exploratory data analysis with Python.
