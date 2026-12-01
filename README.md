# Gaza Displacement and Tent Shelters
## Exploratory Data Analysis (EDA)

### Project Overview

This project explores the geographic distribution of mapped tent
shelters across the five governorates of the Gaza Strip.

The analysis uses satellite imagery dated 16 October 2026.

### Dataset Source

- Organization: Real Good Research
- Dataset: Gaza Tents (16 Oct 2026)
- Original publication date: 21 November 2026

### Project Objectives

- Analyze tent distribution across governorates.
- Compare tent counts between governorates.
- Examine the cumulative distribution using Pareto analysis.
- Explore statistical relationships in the available data.
- Detect potential outliers using the IQR method.

### Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

### Project Structure

```text
Gaza_Displacement_EDA/
|
|-- data/
|   |-- raw/
|   |-- processed/
|
|-- reports/
|   |-- EDA_Report.md
|
|-- visuals/
|   |-- tent_distribution.png
|   |-- pareto_analysis.png
|   |-- tent_peak_relationship.png
|   |-- tent_count_boxplot.png
|
|-- Gaza_Displacement_EDA.ipynb
|-- README.md
```

### Main Findings

The dataset contains 208,209 mapped tent detections
within the administrative boundaries of Gaza.

Khan Younis has the highest mapped tent count,
while Rafah has the lowest.

### Limitations

- The analysis covers five governorates only.
- Automated detection may include false positives and false negatives.
- A mapped tent does not necessarily indicate actual occupancy.
- Tent counts do not represent the number of displaced people.
- Statistical correlations are based on only five observations.

### Important Note

This project is an exploratory analysis of satellite-based
tent detections. Its results should not be interpreted as
a direct estimate of the number of displaced people.
