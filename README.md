# Gaza Displacement and Tent Shelters
## Exploratory Data Analysis (EDA)

An exploratory analysis of satellite-based tent detections across the five governorates of the Gaza Strip, using the **Gaza Tents (16 Oct 2026)** dataset published by Real Good Research.

[View the Kaggle Notebook](https://www.kaggle.com/code/ahmedssam/gaza-displacement-eda)

---

## Project Overview

This project examines how mapped tent detections are distributed across Gaza's five governorates. It uses descriptive statistics and visual analysis to compare governorate-level counts, examine cumulative concentration, explore selected variable relationships, and identify potential outliers.

- **Image date:** 16 October 2026
- **Dataset publication date:** 21 November 2026
- **Geographic coverage:** Five Gaza governorates
- **Total mapped tent detections:** 208,209

## Dataset Source

- **Publisher:** [Real Good Research](https://realgoodresearch.com/)
- **Dataset:** Gaza Tents (16 Oct 2026)
- **Source page:** [Gaza tent detection dataset](https://realgoodresearch.com/news/posts/20260603-gaza-tents.html)
- **Public data file:** `gaza_tent_counts_governorates_20261016.csv`

The source describes automated tent detection from satellite imagery using the TentNetFA model. The public dataset provides aggregated counts at governorate level.

## Objectives

1. Measure the number and share of mapped tent detections in each governorate.
2. Compare the distribution across governorates.
3. Use Pareto analysis to examine cumulative concentration.
4. Explore the relationship between tent counts and the available adjusted peak-value measure.
5. Identify potential outliers using the Interquartile Range (IQR) method.
6. Document the dataset's limitations and the scope of valid interpretation.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## Repository Structure

```text
Gaza_Displacement_EDA/
├── data/
│   ├── raw/
│   │   └── gaza_tent_counts_governorates_20261016.csv
│   └── processed/
│       ├── gaza_tent_counts_cleaned.csv
│       └── governorate_analysis.csv
├── reports/
│   └── EDA_Report.md
├── visuals/
│   ├── tent_distribution.png
│   ├── pareto_analysis.png
│   ├── tent_peak_relationship.png
│   └── tent_count_boxplot.png
├── Gaza_Displacement_EDA.ipynb
├── README.md
└── requirements.txt
```

## Analysis and Visualizations

### 1. Tent detections by governorate

![Tent detections by governorate](visuals/tent_distribution.png)

### 2. Pareto analysis

![Pareto analysis](visuals/pareto_analysis.png)

### 3. Tent count and adjusted peak-value relationship

![Tent count and adjusted peak-value relationship](visuals/tent_peak_relationship.png)

### 4. Outlier analysis using IQR

![Tent count boxplot](visuals/tent_count_boxplot.png)

## Key Findings

| Governorate | Mapped tent detections | Share |
|---|---:|---:|
| Khan Younis | 113,197 | 54.37% |
| Deir al Balah | 46,233 | 22.21% |
| Gaza | 32,254 | 15.49% |
| North Gaza | 14,075 | 6.76% |
| Rafah | 2,450 | 1.18% |
| **Total** | **208,209** | **100%** |

- Khan Younis accounts for approximately **54.37%** of the mapped detections.
- Khan Younis and Deir al Balah together account for approximately **76.57%**.
- The three governorates with the highest counts account for approximately **92.06%**.
- Khan Younis is flagged as a potential high outlier by the IQR rule. It is retained in the analysis rather than removed.
- The Pearson correlation between tent count and the adjusted peak-value median is **0.3281**. The Spearman correlation is **0.6000**.

The correlation calculations use only five governorate-level observations. They are descriptive and should not be treated as strong statistical evidence or as proof of causation.

## Limitations and Responsible Interpretation

- The public data is aggregated at governorate level; it does not provide public tent-level locations.
- Automated detection can produce false positives and false negatives.
- A detected tent does not necessarily mean that the tent is occupied.
- Tent detections are not a count of displaced people.
- The source excludes greenhouse areas and the yellow-line area.
- Results describe the dataset's geographic and methodological scope. They should not be generalized beyond it.
- Correlation analysis is based on five observations and has limited inferential value.
- The adjusted peak-value fields are retained as supplied by the dataset; their interpretation should follow the source's technical documentation.

## How to Run

1. Clone this repository.
2. Create and activate a Python virtual environment.
3. Install the required libraries.
4. Open the notebook in Jupyter.

```bash
git clone https://github.com/ahmet-issam/Gaza-Displacement-EDA.git
cd Gaza-Displacement-EDA
python -m venv venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.\venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source venv/bin/activate
```

Install dependencies and launch Jupyter:

```bash
pip install -r requirements.txt
jupyter notebook
```

## Project Links

- [GitHub Repository](https://github.com/ahmet-issam/Gaza-Displacement-EDA)
- [Kaggle Notebook](https://www.kaggle.com/code/ahmedssam/gaza-displacement-eda)
- [Real Good Research](https://realgoodresearch.com/)

---

**Disclaimer:** This repository presents an exploratory analysis of aggregated satellite-based tent detections. It does not estimate the number of displaced people, determine tent occupancy, or establish the causes of observed patterns.
