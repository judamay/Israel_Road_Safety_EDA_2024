# Israel Road Safety EDA 2024

![Python](https://img.shields.io/badge/Python-Data%20Science-blue)
![Dataset](https://img.shields.io/badge/Dataset-CBS%202024-green)
![Analysis](https://img.shields.io/badge/Analysis-EDA-orange)
![Records](https://img.shields.io/badge/Accidents-8315-red)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-yellow)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/judamay/Israel_Road_Safety_EDA_2024/blob/main/Israel_Road_Safety_EDA_2024.ipynb)

## Project Overview

This project presents a comprehensive Exploratory Data
Analysis (EDA) of road accidents recorded in Israel
during 2024, using official data published by the
Israel Central Bureau of Statistics (CBS).

The research investigates relationships between
accident severity, road characteristics, environmental
conditions, and temporal patterns.

The objective is to identify meaningful road safety
patterns and translate statistical findings into
practical recommendations for accident prevention.

This project was developed as part of the Introduction
to Data Science course at Sapir Academic College.

---

## Motivation

Road accidents represent a major public safety challenge.

Understanding the circumstances associated with severe
and fatal accidents can support better decision-making,
driver education, infrastructure improvements,
and preventive safety policies.

The motivation for selecting this dataset is based on
a professional and personal interest in road safety,
accident prevention, and evidence-based safety management.

---

## Key Performance Indicators

| Indicator | Value |
|---|---:|
| Total recorded accidents | 8,315 |
| Fatal accidents | 405 |
| Serious accidents | 2,452 |
| Slight accidents | 5,458 |
| Fatal accident percentage | 4.87% |
| Serious accident percentage | 29.49% |
| Serious or fatal accidents | 2,857 |
| Serious or fatal accident percentage | 34.36% |
| Original dataset variables | 45 |
| Derived analytical variables | 15 |
| Final dataset variables | 60 |
| Duplicate accident IDs | 0 |

> The unit of analysis is an accident, not an individual
> casualty. Fatal accident counts should not be interpreted
> as the number of people killed.

---

## Dataset

The research uses three official CBS files.

| File | Description |
|---|---|
| `h20241331data.csv` | Road accident records |
| `h20241331dictionary.csv` | Variable codes and category definitions |
| `h20241331codebook.xlsx` | Official variable documentation |

### Dataset Characteristics

- Reference year: 2024
- Observations: 8,315
- Original variables: 45
- Unit of analysis: Individual recorded road accident
- Source: Israel Central Bureau of Statistics
- Geographic coverage: Israel and records classified
  separately under Judea and Samaria in the dataset

The dataset contains information about:

- Accident severity
- Accident type
- Date and time
- Road type
- Posted speed limit
- Lighting conditions
- Weather conditions
- Road surface conditions
- Pedestrian involvement
- Geographic characteristics

All original accident records were retained.

Unknown and non-applicable categories were handled
according to the requirements of each specific analysis.

---

## Research Questions

### Research Question 1

Is there a relationship between day/night conditions
and road accident severity?

### Research Question 2

Is there a relationship between weather conditions
and road accident severity?

### Research Question 3

How are road type and posted speed limit associated
with road accident severity?

---

## Research Methodology

The project follows a structured exploratory
data analysis workflow.

### 1. Data Loading and Initial Exploration

- Dataset dimensions
- Variable definitions
- Data types
- First and last observations
- Unique values
- Initial statistical summaries

### 2. Data Quality and Cleaning

- Missing value analysis
- Duplicate detection
- Validation against official documentation
- Identification of unknown and non-applicable values
- Before-and-after cleaning comparisons

### 3. Descriptive Statistics

- Mean and median
- Minimum and maximum
- Range
- Population variance
- Population standard deviation
- Quartiles and interquartile range
- Frequency distributions
- Rare category analysis

### 4. Outlier Detection

Three complementary methods were applied:

- Interquartile Range (IQR)
- Z-score
- Median Absolute Deviation (MAD)

### 5. Exploratory Visualization

- Histograms
- Box plots
- Bar charts
- Line charts
- Scatter plots
- Heatmaps
- Statistical dashboards

### 6. Statistical Relationship Analysis

- Pearson correlation
- Spearman rank correlation
- Chi-square test of independence
- Cramer's V effect size
- Bonferroni correction
- Subgroup analysis

### 7. Robustness and Sensitivity Analysis

- Unknown-category inclusion and exclusion
- Minimum subgroup sample-size thresholds
- Category consolidation
- Statistical assumption validation

### 8. Manual Statistical Calculations

Selected statistical measures were calculated
manually and compared with Python-based results.

---

## Key Research Findings

### 1. Day vs. Night

| Period | Accidents | Fatal Accidents | Fatal Percentage |
|---|---:|---:|---:|
| Day | 5,395 | 210 | 3.89% |
| Night | 2,920 | 195 | 6.68% |

The fatal accident percentage at night was approximately
1.72 times the corresponding percentage during daytime.

Although nighttime accidents represented a smaller
proportion of recorded accidents, they accounted for
48.15% of all fatal accidents.

![Day and Night Analysis](images/day_night_severity.png)

---

### 2. Weather Conditions

| Weather Condition | Fatal Accident Percentage |
|---|---:|
| Clear | 5.78% |
| Rainy | 5.61% |
| Other known conditions | 9.09% |

No statistically significant association was detected
between known weather conditions and accident severity.

This was one of the unexpected findings of the research.

However, it does not establish that adverse weather
conditions are safe.

Unknown weather information accounted for 19.71%
of all recorded accidents. Excluding these observations
may introduce selection bias.

![Weather Analysis](images/weather_severity.png)

---

### 3. Posted Speed Limit and Accident Severity

| Posted Speed Limit | Fatal Accident Percentage |
|---|---:|
| Up to 50 km/h | 3.21% |
| 60 km/h | 5.01% |
| 70 km/h | 7.00% |
| 80 km/h | 9.72% |
| 90 km/h | 11.06% |
| 100 km/h | 13.76% |
| 110 km/h | 24.71% |
| 120 km/h | 25.00% |

The analysis identified a strong positive relationship
between posted speed limits and fatal accident
percentages across the eight known speed categories.

- Pearson correlation: 0.9509
- Spearman correlation: 1.0000

These correlations describe aggregated categories,
rather than individual accident-level relationships.

Posted speed limits do not represent actual driving
speeds, and the category sample sizes are unequal.

Unknown speed limits accounted for 15.19% of the
dataset, creating a potential source of selection bias.

![Speed Limit Analysis](images/speed_limit_severity.png)

---

### 4. Road Type

| Road Type | Fatal Accident Percentage |
|---|---:|
| Urban - Intersection | 2.40% |
| Urban - Non-Intersection | 3.03% |
| Non-Urban - Intersection | 4.03% |
| Non-Urban - Non-Intersection | 12.65% |

Non-urban roads outside intersections represented
19.58% of all recorded accidents but accounted for
50.86% of fatal accidents.

This road category was identified as an important
priority for further safety investigation.

---

### 5. Lighting Conditions

| Lighting Condition | Fatal Accident Percentage |
|---|---:|
| Normal daylight | 4.55% |
| Working night lighting | 6.90% |
| No or defective lighting | 23.12% |

The fatal accident percentage was substantially
higher in the no-or-defective-lighting category.

These findings support further investigation of
visibility, lighting infrastructure, and nighttime
driving conditions.

---

### 6. Pedestrian Safety

- Pedestrian-related accidents: 2,126
- Fatal pedestrian-related accidents: 114
- Share of all fatal accidents: 28.15%

Among observations with classified crossing locations,
the fatal accident percentage outside pedestrian
crossings was approximately 4.42 times the percentage
at pedestrian crossings.

This finding highlights the importance of pedestrian
visibility, crossing infrastructure, and driver awareness.

---

## Statistical Association Analysis

Six explanatory variables were evaluated using
the Chi-square test of independence and Cramer's V.

| Variable | Cramer's V | Sample Size | Significant |
|---|---:|---:|---|
| Road Type | 0.2182 | 8,315 | Yes |
| Posted Speed Limit | 0.1413 | 7,052 | Yes |
| Lighting Conditions | 0.1096 | 6,478 | Yes |
| Day / Night | 0.0720 | 8,315 | Yes |
| Road Surface | 0.0327 | 6,985 | Yes |
| Weather Conditions | 0.0125 | 6,676 | No |

Statistical significance was evaluated using
Bonferroni-adjusted p-values.

Road type demonstrated the strongest statistical
association with accident severity among the
six examined variables.

Statistical significance does not necessarily imply
a large practical effect or a causal relationship.

![Statistical Association](images/statistical_association.png)

---

## Robustness Analysis

Three sensitivity experiments were conducted.

### Experiment 1: Unknown Categories

The analysis compared statistical associations
with and without unknown categories.

Including unknown categories substantially increased
the measured association strength for several variables.

This finding highlights the importance of missing-data
mechanisms and potential selection bias.

### Experiment 2: Minimum Sample Size

Subgroup correlations were recalculated using
minimum sample-size thresholds of:

- 1 accident
- 10 accidents
- 20 accidents
- 30 accidents
- 50 accidents

The positive relationship between posted speed limit
and fatal accident percentage on non-urban roads
outside intersections remained relatively stable.

### Experiment 3: Category Consolidation

Selected categories were consolidated to improve
the expected-frequency assumptions of Chi-square tests.

The consolidation preserved the original observations
while improving the statistical validity of the
final association tests.

---

## Interactive Research Dashboard

The project includes a standalone HTML dashboard
containing four analytical sections:

1. Key Performance Indicators
2. Main Research Findings
3. Additional Road Safety Findings
4. Statistical Association and Robustness Analysis

The dashboard contains 15 visualization and
summary cards.

### Dashboard File

[Download or view the full research dashboard](dashboards/Israel_Road_Safety_2024_Full_Dashboard.html)

For the best viewing experience, download the HTML
file and open it in a web browser.

The dashboard can operate offline and includes
a print option.

---

## Practical Road Safety Recommendations

Based on the exploratory findings, the following
areas are recommended for further safety investigation
and preventive action:

### Speed Management

- Strengthen speed-limit compliance.
- Promote speed adaptation to road conditions.
- Prioritize investigation of high-speed road segments.

### Non-Urban Road Safety

- Review hazardous road segments outside intersections.
- Evaluate roadside protection and infrastructure.
- Strengthen defensive driving awareness.

### Nighttime Driving

- Improve driver awareness of reduced visibility.
- Review lighting infrastructure.
- Promote appropriate speed and following distances.

### Pedestrian Protection

- Improve pedestrian visibility.
- Evaluate crossing infrastructure.
- Strengthen driver and pedestrian safety education.

### Data Quality

- Improve reporting completeness.
- Monitor unknown-category frequencies.
- Standardize accident information collection.
- Preserve original records for sensitivity analysis.

These recommendations are informed by exploratory
associations and require further evaluation before
their effectiveness can be established.

---

## Research Limitations

The findings should be interpreted in the context
of the following limitations:

- The dataset covers a single reference year.
- The analysis is observational.
- Statistical associations do not establish causation.
- Actual driving speed is unavailable.
- Traffic exposure and vehicle-kilometer data are unavailable.
- Unknown categories may introduce selection bias.
- Some categories contain small sample sizes.
- Aggregated correlations may conceal individual-level
  relationships.
- Accident time is a cyclical variable.
- Potential confounding variables are not fully controlled.
- Geographic accuracy and reporting completeness vary.
- Accident counts do not represent individual casualty counts.

The reported percentages describe severity among
recorded accidents, rather than exposure-adjusted
accident risk.

---

## Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Notebook development and execution |
| Pandas | Data manipulation and exploration |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical analysis |
| OpenPyXL | Excel file processing |
| IPython | Interactive output and HTML display |
| HTML and CSS | Standalone research dashboards |
| GitHub | Version control and project documentation |

---

## Repository Structure

```text
Israel_Road_Safety_EDA_2024/
|
|-- Israel_Road_Safety_EDA_2024.ipynb
|-- README.md
|-- requirements.txt
|
|-- h20241331data.csv
|-- h20241331dictionary.csv
|-- h20241331codebook.xlsx
|
|-- dashboards/
|   |-- README.md
|   |-- Israel_Road_Safety_2024_Full_Dashboard.html
|
|-- images/
    |-- README.md
    |-- day_night_severity.png
    |-- speed_limit_severity.png
    |-- weather_severity.png
    |-- statistical_association.png
```

---

The final notebook exports the statistical association figure as `images/statistical_associations.png`. The repository image link above retains the existing documented filename until the exported files are synchronized.

## Installation and Execution

### Option A: Run in Google Colab (Recommended)

1. [Open the notebook in Google Colab](https://colab.research.google.com/github/judamay/Israel_Road_Safety_EDA_2024/blob/main/Israel_Road_Safety_EDA_2024.ipynb).
2. Connect to a Python runtime.
3. Select **Runtime > Run all**.

All three source files are loaded directly from the public GitHub repository. An internet connection is required for data loading. No authentication tokens, private credentials, or manual file uploads are required.

### Option B: Local Execution

#### Step 1: Clone the Repository

```bash
git clone https://github.com/judamay/Israel_Road_Safety_EDA_2024.git
```

#### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

The requirements file documents the package versions
used during development.

#### Step 3: Open the Notebook

[Israel Road Safety EDA 2024 Notebook](Israel_Road_Safety_EDA_2024.ipynb)

The notebook was developed using Google Colab.

#### Step 4: Execute the Analysis

Open the notebook in a compatible Jupyter environment and run all cells sequentially. The notebook was developed and validated in Google Colab; local execution has not been independently verified.

---

## Final Validation and Reproducibility

The final notebook was successfully executed in a clean Google Colab runtime. All 18 final validation checks passed.

| Validation Indicator | Result |
|---|---:|
| Original and final accident records | 8,315 |
| Original variables preserved | 45 |
| Derived analytical variables | 15 |
| Final dataset variables | 60 |
| Duplicate accident identifiers | 0 |
| Generated PNG visualizations | 4 |
| Generated HTML dashboards | 5 |
| Passed validation checks | 18 / 18 |
| Failed validation checks | 0 |
| Validation success rate | 100% |

The original data values were preserved without modification. The notebook generates four individual dashboard sections and one combined HTML dashboard, as well as four PNG visualizations. Generated files are saved in the execution environment; this does not automatically upload them to GitHub.

These checks establish computational consistency and successful execution in the tested environment, not causal validity or independent verification of every research conclusion.

---

## Data Sources

Israel Central Bureau of Statistics (CBS)

- [Official CBS Website](https://www.cbs.gov.il/)
- [Government Open Data Portal](https://data.gov.il/)
- [Road accident dataset listing](https://data.gov.il/dataset/2023-puf)
- Road accident dataset, reference year 2024
- Official dataset dictionary
- Official dataset codebook

The original dataset and its accompanying documentation
provide the basis for the analysis.

Data use and redistribution remain subject to
the applicable source conditions.

---

## Conclusion

This project demonstrates how exploratory data
analysis, statistical testing, visualization,
and robustness analysis can support a more
informed understanding of road safety.

The findings identify road type, posted speed limit,
lighting conditions, and nighttime driving as
important factors associated with accident severity.

The research also highlights the importance of
data quality, careful statistical interpretation,
and transparent reporting of limitations.

The project provides a foundation for further
road safety research and evidence-informed
preventive decision-making.

---

## Academic Information

**Institution:** Sapir Academic College

**Course:** Introduction to Data Science

**Project:** Exploratory Data Analysis (EDA)

**Research Topic:** Israel Road Safety 2024

**Submission Year:** 2026
