# 🛰️ Space Intelligence – Satellite Analytics

An interactive Excel dashboard project designed to explore satellite orbital data, monitor satellite distribution and analyze orbital characteristics using historical TLE data.

## 1. Dataset Collection

The project uses historical Two-Line Element (TLE) satellite orbital data obtained from Space-Track.

Three datasets were collected:

- `Space_Analytics_2024.xlsx`
- `Space_Analytics_2025.xlsx`
- `Space_Analytics_2026.xlsx`

Each dataset contains 50,000 records, giving a combined total of 150,000 records.

## 2. Data Preparation

- Converted the original Parquet datasets into Excel format using Python.
- Prepared three separate yearly datasets.
- Checked and organized the orbital data fields.
- Maintained a consistent structure across all three datasets.

  ## 3. Data Integration using Power Query

- Imported all three yearly datasets into Power Query.
- Used the Append operation to combine the datasets.
- Created a consolidated master dataset containing 150,000 records.
- Added calculated columns for monthly and orbital classification analysis.


  ## 4. Data Analysis

Analyzed satellite orbital characteristics using PivotTables and PivotCharts.

Key analysis areas:

- Monthly satellite count
- Orbital inclination distribution
- Satellite altitude distribution
- Orbital eccentricity classification

Used distinct satellite counts to analyze satellite distribution across different categories.

## 5. Dashboard Development

Developed an interactive Excel dashboard featuring:

- KPI cards for key satellite metrics.
- Year and month slicers for dynamic filtering.
- Monthly satellite count visualization with a moving average.
- Inclination, altitude and eccentricity distribution charts.
- Connected PivotTables and charts for interactive analysis.

## 6. Tools & Technologies

- **Python:** Dataset conversion and preparation.
- **Microsoft Excel:** Data analysis and dashboard development.
- **Power Query:** Data cleaning and integration.
- **PivotTables & PivotCharts:** Interactive data analysis.
- **GitHub:** Project documentation and version control.

  ## 7. Final Dashboard

The final interactive dashboard brings together satellite activity and orbital characteristics in a single view.
<img width="1880" height="737" alt="image" src="https://github.com/user-attachments/assets/3da63cae-008e-4960-94f6-73cf0ced92f2" />



