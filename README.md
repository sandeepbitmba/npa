
# Indian Wilful Defaulters (2014–2025): Empirical Analysis and MCDM Research Framework

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)
[![Google Colab](https://img.shields.io/badge/Platform-Google%20Colab-orange.svg)](https://colab.research.google.com/)
[![Research](https://img.shields.io/badge/Research-Empirical%20Analysis-green.svg)]()

## 1. Project Overview

This repository presents an empirical investigation of wilful loan defaulters in India over the period **2014–2025**. It examines changes in the number of reported wilful defaulters, outstanding loan amounts, annual exposure patterns, and the recurrence of borrower names in the available annual top-ten records.

The study uses publicly reported information from the Government of India and applies a structured analytical workflow involving data preparation, descriptive statistics, trend analysis, borrower-name examination, visual analytics, and spreadsheet-based reporting.

The repository also provides an empirical foundation for subsequent research using **Multi-Criteria Decision-Making (MCDM)** techniques. The current notebook primarily implements descriptive and exploratory empirical analysis; it does not claim to have completed a financial-performance-based MCDM ranking.

## 2. Research Objectives

The principal objectives are:

1. To examine the annual trend in the number of reported wilful defaulters in India from 2014 to 2025.
2. To analyse changes in the total outstanding amount associated with wilful defaulters.
3. To investigate the annual exposure represented by the reported top-ten borrower records.
4. To examine the recurrence of borrower names across different annual reporting periods.
5. To identify potential borrower-name variations and data-quality issues.
6. To develop tabular and graphical representations that support the interpretation of the empirical findings.
7. To establish a transparent empirical foundation for future MCDM-based assessment of financial distress and wilful default.

## 3. Repository Structure

The repository contains the following principal resources:

```text
npa/
│
├── NPA_MCDM.ipynb
│
├── Wilful_Defaulter_Study_Complete_Package/
│
└── README.md
```

### Main files

| File / Folder | Description |
|---|---|
| `NPA_MCDM.ipynb` | Main Jupyter/Google Colab notebook containing the empirical analysis. |
| `Wilful_Defaulter_Study_Complete_Package/` | Supporting research outputs, tables, figures, and associated files. |
| `README.md` | Project description, methodology, data information, and reproducibility guidance. |

## 4. Data Source

The analysis is based on publicly reported information associated with:

**Government of India, Ministry of Finance, Department of Financial Services**

- Parliamentary reference: Lok Sabha Starred Question No. 337.
- Subject: *Wilful Defaulters of Loan*.
- Date of answer: 16 March 2026.
- Data provider identified in the parliamentary response: TransUnion CIBIL Limited.
- Data extraction date: 27 February 2026.
- Reporting period examined: March 2014 to March 2025.
- Reporting threshold: ₹25 lakh and above.

The source provides annual national-level information and annual top-ten borrower records.

### Measurement units

The reported outstanding amounts are expressed in lakh rupees. For interpretation and presentation, amounts are converted into crore rupees:

\[
\text{Outstanding Amount (₹ crore)}
=
\frac{\text{Outstanding Amount (₹ lakh)}}{100}
\]

The original reported values should be retained when reproducing the analysis.

## 5. Analytical Scope

The empirical investigation covers two principal dimensions.

### 5.1 National-level annual analysis

The national-level dataset contains annual observations for:

- Number of reported wilful defaulters.
- Total outstanding amount.
- Changes in reported defaulter counts.
- Changes in outstanding amounts.
- Average outstanding exposure per reported defaulter.

### 5.2 Annual top-ten borrower analysis

The annual top-ten records are used to examine:

- Reported borrower names.
- Annual ranking positions.
- Outstanding amounts.
- Borrower-name recurrence across years.
- Relative exposure represented by the reported top-ten records.
- Potential variations in borrower-name reporting.

**Important:** The annual top-ten records are not a complete borrower-level population. A borrower not appearing in a particular year's top-ten list cannot be assumed to have zero outstanding debt or to have exited the wilful-defaulter database.

## 6. Methodological Workflow

The notebook follows a structured empirical workflow.

### Step 1: Data preparation

The reported information is organised into structured annual and borrower-level datasets. Monetary values are standardised for analysis while retaining the original reporting units.

### Step 2: Data validation

The notebook examines the consistency of annual observations, borrower records, monetary values, and reporting periods.

### Step 3: Borrower-name processing

Borrower names are examined for possible spelling differences, abbreviations, and reporting variations. Where appropriate, provisional name-normalisation procedures are applied to support exploratory recurrence analysis.

Name normalisation is not equivalent to legal entity resolution. Similar names should not automatically be interpreted as representing the same legal borrower.

### Step 4: Descriptive analysis

The study examines annual changes in:

- Defaulter counts.
- Total outstanding amounts.
- Average exposure.
- Top-ten borrower exposure.
- Borrower-name recurrence.

### Step 5: Visual analytics

The notebook generates graphical representations to examine temporal patterns, concentration, ranking positions, and borrower-name associations.

### Step 6: Research output generation

The analytical results are organised into tables, figures, and spreadsheet outputs to facilitate interpretation and further research.

## 7. Tables Generated

The empirical package includes the following principal tables:

| Table | Description |
|---|---|
| Table 1 | Annual national-level wilful-defaulter trend. |
| Table 2 | Annual top-ten borrower exposure. |
| Table 3 | Largest reported borrower entry in each year. |
| Table 4 | Provisional borrower-name recurrence analysis. |
| Table 5 | Consolidated borrower-year observations. |
| Table 6 | Borrower-name classification and data-quality indicators. |
| Table 7 | Top-ten borrower exposure and relative shares for 2025. |

The tables are intended to provide a systematic basis for interpreting the annual trends and borrower-level reporting patterns.

## 8. Figures Generated

The notebook includes ten graphical outputs:

1. Annual trend in the number of reported wilful defaulters.
2. Annual trend in total outstanding amounts.
3. Comparative annual movement in defaulter counts and outstanding amounts.
4. Annual top-ten borrower exposure.
5. Pareto analysis of the 2025 top-ten borrower records.
6. Bubble chart illustrating borrower ranking and exposure patterns.
7. Sankey representation of annual borrower-name reporting associations.
8. Radar-based comparison across selected reporting years.
9. Rank-year heatmap.
10. Borrower-year heatmap.

These visualisations are designed to support exploratory interpretation of the reported data.

The Sankey representation illustrates associations arising from the available annual name records. It should not be interpreted as evidence of debt transfer, corporate succession, or actual borrower migration between years.

## 9. Key Empirical Observations

The national-level observations indicate a substantial increase in both the number of reported wilful defaulters and the associated outstanding amount over the study period.

| Year | Number of Defaulters | Outstanding Amount (₹ crore) |
|---|---:|---:|
| 2014 | 5,076 | 39,369.25 |
| 2015 | 7,574 | 69,808.54 |
| 2016 | 9,070 | 89,889.24 |
| 2017 | 9,675 | 107,669.50 |
| 2018 | 11,259 | 143,935.75 |
| 2019 | 12,140 | 193,806.37 |
| 2020 | 12,822 | 218,727.88 |
| 2021 | 13,845 | 262,253.50 |
| 2022 | 16,005 | 307,734.63 |
| 2023 | 17,968 | 360,471.91 |
| 2024 | 18,876 | 364,927.83 |
| 2025 | 18,318 | 383,264.53 |

### Selected observations

- The reported number of wilful defaulters increased from 5,076 in 2014 to 18,318 in 2025.
- The reported outstanding amount increased from ₹39,369.25 crore in 2014 to ₹3,83,264.53 crore in 2025.
- Between 2024 and 2025, the reported defaulter count decreased by approximately 2.96%.
- Over the same period, the reported outstanding amount increased by approximately 5.03%.
- The average outstanding amount per reported defaulter also increased over the study period.

These observations describe changes in the reported annual figures. They do not, by themselves, establish the causes of wilful default or changes in the recovery performance of financial institutions.

## 10. Running the Notebook

### Option A: Google Colab

The notebook can be opened directly in Google Colab:

[Open NPA_MCDM.ipynb in Google Colab](https://colab.research.google.com/github/sandeepbitmba/npa/blob/main/NPA_MCDM.ipynb)

Instructions:

1. Open the notebook using the link above.
2. Select **Runtime → Run all**.
3. Allow the notebook to install or import the required packages.
4. Execute the data preparation and analysis cells.
5. Review the generated tables and figures.
6. Download the resulting research outputs when the notebook prompts you to do so.

### Option B: Run locally

Clone the repository:

```bash
git clone https://github.com/sandeepbitmba/npa.git
cd npa
```

Install the principal Python dependencies:

```bash
pip install pandas numpy matplotlib seaborn plotly openpyxl kaleido jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `NPA_MCDM.ipynb` and execute the cells sequentially.

Some download cells may use Google Colab-specific functionality. These cells should be adapted when executing the notebook in a local Python environment.

## 11. Expected Research Outputs

The analytical workflow is designed to produce:

- Consolidated annual datasets.
- Borrower-year analytical records.
- Descriptive statistical summaries.
- Annual trend tables.
- Borrower exposure and recurrence tables.
- Static graphical outputs.
- Interactive visualisations, where supported.
- Consolidated Excel workbooks.
- Supporting data and methodology documentation.

The exact output filenames depend on the notebook execution and the supporting package.

## 12. Data Limitations and Research Considerations

The following limitations should be considered when interpreting the results.

### 12.1 Top-ten reporting limitation

The borrower-level dataset is based on annual top-ten records rather than the complete population of wilful defaulters. It therefore supports analysis of reported high-exposure entries, not a complete longitudinal borrower panel.

### 12.2 Borrower-name identification

Variations in spelling, abbreviations, and reporting conventions may affect borrower-name matching. Provisional name normalisation should not be treated as verified legal entity identification.

### 12.3 Individual and group-level records

Some reported entries may refer to individuals, directors, guarantors, or groups rather than independent corporate borrowers. Their legal and financial relationships require additional verification.

### 12.4 Annual snapshots

The annual figures represent reported observations at particular reporting dates. Summing annual outstanding amounts does not produce cumulative debt, cumulative default, or cumulative unrecovered exposure.

### 12.5 Reporting-period comparability

Changes in reporting requirements and institutional reporting practices may affect comparisons across years. In particular, the reporting context for 2014 should be interpreted in light of the RBI circular dated 27 June 2014 concerning reporting of non-suit-filed accounts.

### 12.6 Absence of financial-performance variables

The current dataset does not provide a complete set of audited financial indicators, including profitability, liquidity, leverage, cash flow, and market-performance measures.

Consequently, the current analysis should not be interpreted as a completed financial distress prediction model or a validated MCDM ranking of borrowers.

### 12.7 Causal interpretation

The observed trends are descriptive. The analysis does not establish causal relationships between borrower characteristics, banking practices, regulatory interventions, and wilful default.

## 13. Future Research: MCDM-Based Assessment

The current empirical dataset provides a foundation for extending the research towards a more comprehensive MCDM framework.

A possible future framework may combine subjective and objective weighting with multi-criteria ranking.

Potential financial criteria include:

| Criterion | Possible Indicator |
|---|---|
| Leverage | Debt-to-equity ratio |
| Interest servicing | Interest coverage ratio |
| Liquidity | Current ratio |
| Cash flow | Operating cash flow to total debt |
| Profitability | Return on assets |
| Operating performance | EBITDA margin |
| Growth | Revenue growth |
| Market performance | Stock return and volatility |
| Financial reporting | Audit qualifications and going-concern indicators |

A future analytical framework may consider:

- **Fuzzy AHP:** Incorporating expert judgement and uncertainty in criterion weighting.
- **CRITIC:** Deriving objective criterion weights from data variability and inter-criterion correlation.
- **TOPSIS:** Evaluating alternatives according to their relative distance from ideal and anti-ideal solutions.
- **MARCOS:** Assessing alternatives against reference ideal and anti-ideal solutions.

These techniques are proposed as possible extensions. Their implementation requires additional verified borrower-level financial data, consistent entity identifiers, and, where applicable, expert assessments.

## 14. Reproducibility and Responsible Use

Researchers using this repository should observe the following practices:

1. Retain the original reported borrower names and monetary values.
2. Document all data-cleaning and name-normalisation procedures.
3. Do not interpret missing annual top-ten observations as zero outstanding debt.
4. Distinguish national-level aggregates from top-ten borrower-level subtotals.
5. Preserve the reporting dates and source references.
6. Avoid making allegations about individual borrowers beyond what is established by the cited public records.
7. Verify legal entity identity before combining borrower records.
8. Clearly distinguish descriptive findings from predictive or causal conclusions.

## 15. Citation

If you use this repository in academic research, please cite it as follows:

Bhattacharjee, S. (2026). *Indian Wilful Defaulters (2014–2025): Empirical Analysis and MCDM Research Framework*. GitHub repository.  
https://github.com/sandeepbitmba/npa

### Underlying data reference

Government of India, Ministry of Finance, Department of Financial Services (2026). *Wilful Defaulters of Loan*. Lok Sabha Starred Question No. 337, answered on 16 March 2026. Data provided by TransUnion CIBIL Limited, extracted on 27 February 2026.

## 16. Author

**Prof. Sandeep Bhattacharjee**  
Amity University Kolkata  
Kolkata, West Bengal, India

Research interests include data mining, digital finance, financial analytics, fuzzy intelligence, and multi-criteria decision-making.

## 17. License and Data Use

No explicit open-source license is identified in the repository metadata. Unless a license is added, the repository contents remain subject to applicable copyright law.

Users should also observe the applicable terms and attribution requirements associated with the underlying public data sources.

---

**Repository:** https://github.com/sandeepbitmba/npa

**Main Notebook:** `NPA_MCDM.ipynb`

**Research Focus:** Empirical analysis of Indian wilful defaulters, annual exposure patterns, borrower-level reporting associations, and the development of a foundation for future MCDM research.
