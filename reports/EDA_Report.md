
# Gaza Displacement and Tent Shelters
## Exploratory Data Analysis (EDA)

## 1. Project Overview

This project analyzes the distribution of mapped tent shelters
across the five governorates of the Gaza Strip.

Satellite imagery date: 16 October 2026.

## 2. Data Source

Organization: Real Good Research
Dataset: Gaza Tents (16 Oct 2026)
Publication date: 21 November 2026.

## 3. Dataset Summary

Total mapped tents: 208,209

Number of governorates: 5

Highest governorate: Khan Younis
Tent count: 113,197

Lowest governorate: Rafah
Tent count: 2,450

## 4. Governorate Distribution

      ADM2_EN  tent_count  percentage  cumulative_percentage
  Khan Younis      113197   54.367006              54.367006
Deir al Balah       46233   22.205092              76.572098
         Gaza       32254   15.491165              92.063263
   North Gaza       14075    6.760034              98.823298
        Rafah        2450    1.176702             100.000000

## 5. Statistical Analysis

Pearson correlation: 0.3281

Spearman correlation: 0.6000

The correlation analysis is based on five observations only.
It does not establish causation.

## 6. Outlier Detection

Method: Interquartile Range (IQR)

Q1: 14,075.00
Q3: 46,233.00
IQR: 32,158.00

Lower bound: -34,162.00
Upper bound: 94,470.00

Detected outliers:

    ADM2_EN  tent_count
Khan Younis      113197

## 7. Key Findings

- Khan Younis recorded the highest number of mapped tents.
- Rafah recorded the lowest number.
- The dataset contains 208,209 mapped tent detections.

## 8. Limitations

- The analysis covers five governorates only.
- Automated mapping may produce false positives and false negatives.
- A mapped tent does not necessarily indicate actual occupancy.
- Tent counts do not represent the number of displaced people.
- The dataset represents a snapshot dated 16 October 2026.
- Correlation results from five observations have limited statistical strength.

## 9. Visualizations

- tent_distribution.png
- pareto_analysis.png
- tent_peak_relationship.png
- tent_count_boxplot.png

## 10. Conclusion

This exploratory analysis examined the distribution of mapped
tent shelters across the five governorates of the Gaza Strip.

The findings describe the available satellite-based dataset
and should be interpreted within its methodological limitations.
