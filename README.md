# Healthcare Admissions: Data Cleaning, EDA & Visualisation

An end-to-end exploratory analysis of **55,500 hospital admission records** (May 2019 – May 2024) using Python. The project cleans a messy healthcare dataset, then uses visualisation and basic statistics to answer practical questions about admissions, hospital occupancy, length of stay, and billing.

**Notebook:** [`EDA_Visualization.ipynb`](EDA_Visualization.ipynb)
**Tools:** Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

---

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Data Cleaning](#data-cleaning)
- [Analysis Questions & Key Findings](#analysis-questions--key-findings)
- [Overall Conclusions](#overall-conclusions)
- [Limitations](#limitations)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)
- [Author](#author)

---

## Project Overview

Healthcare analytics depends on reliable data: duplicate records can cause double billing, negative bills create disputes, and inconsistent dates make length-of-stay and bed-occupancy figures wrong. This project has two parts:

1. **Data cleaning:** fix duplicates, inconsistent text, mixed date formats, and invalid billing values.
2. **Exploratory data analysis (EDA) and visualisation:** explore patient mix, admission trends, hospital occupancy, and the drivers of cost and length of stay.

Each chart in the notebook is paired with a written **observation** and **finding**.

---

## Dataset

| Item | Detail |
|---|---|
| File | `healthcare_dataset.csv` |
| Records | 55,500 (54,966 after removing duplicates) |
| Columns | 15 original + 4 engineered |
| Period covered | 8 May 2019 – 7 May 2024 |
| Granularity | One row per hospital admission |

**Columns:** Name, Age, Gender, Blood Type, Medical Condition, Date of Admission, Doctor, Hospital, Insurance Provider, Billing Amount, Room Number, Admission Type, Discharge Date, Medication, Test Results.

**Engineered columns:** Month of Admission, Year of Admission, Length of Stay (days), Week day (0 = Monday … 6 = Sunday).

> Source: *add the link to the dataset here.*

---

## Data Cleaning

| Issue found | Action taken |
|---|---|
| 534 fully duplicated rows | Removed with `drop_duplicates()`, leaving 54,966 rows |
| Random capitalisation in `Name` (e.g. "bObBy jAcKsOn") | Standardised with `.str.title().str.strip()` |
| Stray commas and the word "and" at the start or end of `Hospital` names | Stripped with string methods |
| Titles (Dr., Mr., Mrs., Ms., Miss) and suffixes (MD, DDS, DVM, PhD, Jr., II, III, IV) in `Doctor` | Removed in a loop |
| Dates stored as text in two different formats | Converted to `datetime`; confirmed no discharge precedes admission |
| 106 negative `Billing Amount` values | Converted to positive with `.abs()` (assumed sign errors) |
| Billing amounts with many decimals | Rounded to 2 decimal places |
| No missing values | Confirmed with `isnull().sum()` |
| Outliers | Checked `Age` and `Billing Amount` with box plots and IQR fences: none found |

The cleaned data is saved as `Cleaned Data.csv`.

---

## Analysis Questions & Key Findings

| # | Question | Visual | Key finding |
|---|---|---|---|
| 1 | Which month has the most admissions, and is there seasonality? | Line chart | August is highest (4,785) and February lowest (4,210). After adjusting for days per month, daily admissions vary by only about 5%, so there is no strong seasonal pattern. |
| 2 | How have admissions changed year to year? | Line chart | Stable at about 10,800–11,200 per year from 2020 to 2023. The lower 2019 and 2024 totals are **partial years**, not a real decline. |
| 3 | Which medical condition has the longest average stay? | Bar chart | Asthma (15.68 days) is highest and Diabetes (15.43) lowest, a gap of only 0.25 days. Condition does not influence length of stay. |
| 4 | How many patients are in the hospital on a typical day? | Line chart | About 496 patients on average (range 410–584). The peak was 584 on 1 Nov 2019, about 18% above average. Occupancy is stable over time. |
| 5 | How are patients distributed by condition, admission type, and test result? | Pie charts | Highly balanced: conditions 16.5–16.8% each, admission types 32.9–33.6%, test results 33.1–33.5%. |
| 6 | Do older patients cost more? | Scatter plot | No. Billing is spread evenly across all ages (correlation ≈ -0.003). |
| 7 | Which weekday has the most admissions? | Bar chart | None stands out: 7,781–7,913 admissions per weekday, weekends included. |
| 8 | Are age, length of stay and billing related? | Correlation heatmap | No linear relationship; all correlations are close to zero. |
| 9 | Is gender balanced across insurance providers? | Grouped bar chart | Yes, about 50/50 for every insurer. Cigna covers the most patients (11,139) and Aetna the fewest (10,822). |
| 10 | Which categorical variable drives billing? | GroupBy summary | None. Average bills differ by only 108–652 (0.4–2.6%) between the highest and lowest group in any column. |

---

## Overall Conclusions

- **Admissions are stable.** There is no growth, decline, or meaningful seasonality, and hospital occupancy hovers around 496 patients.
- **Capacity planning matters.** Peak occupancy runs about 18% above average, so beds are needed for peaks, not just averages.
- **Billing is not explained by any variable** in the dataset, including age, length of stay, condition, admission type, insurer, or medication.
- **Partial years need care.** 2019 and 2024 only cover part of the year, so year-to-year comparisons should use 2020–2023.
- **Data quality came first.** Removing duplicates, negative bills, and inconsistent text and date formats was needed before any analysis could be trusted.

---

## Limitations

- The dataset shows near-uniform distributions and almost no relationships between variables (for example, emergency admissions are no costlier or longer than elective ones). This is unusual for real hospital data and suggests the data is **synthetic**, so the findings should not be generalised to real healthcare settings.
- Negative billing amounts were treated as sign errors. If the source confirms they are refunds, they should be handled separately.
- Hospital and doctor names are almost all unique, so they cannot be meaningfully ranked, and patient names cannot reliably identify repeat patients.
- Occupancy is calculated on a "present at any point during the day" basis (patients are counted on their discharge day), and only the steady period (7 Jun 2019 – 7 May 2024) is plotted to avoid start-up and wind-down effects.

---

## Repository Structure

```
├── EDA_Visualization.ipynb   # Cleaning, EDA and visualisation notebook
├── healthcare_dataset.csv    # Raw data
├── Cleaned Data.csv          # Cleaned output
└── README.md
```

---

## How to Run

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```
2. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Open the notebook:
   ```bash
   jupyter notebook EDA_Visualization.ipynb
   ```
4. Update the file path in the loading cell so it points to your copy of `healthcare_dataset.csv`, then run all cells.

---

## Author

**Nowrin Ayyub**
