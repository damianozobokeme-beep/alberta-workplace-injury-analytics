# Alberta Workplace Injury Trends and Prediction

An end-to-end analytics project that examines Alberta workplace injury claims from 2020 to 2024 and evaluates whether prior-year employer records can predict a recorded lost-time claim in the following year.

The project combines an interactive Power BI dashboard for historical analysis with a Python classification workflow. Excel and Power Query were used to inspect and prepare the data, and DAX measures support the dashboard’s KPI cards and comparisons.

[Download the Power BI template](Alberta_Workplace_Injury_Dashboard.pbit)

![Power BI dashboard showing Alberta workplace injury trends, industry comparisons, and 2024 model performance](dashboard.png)

## Business Questions

| Business question | How the project answers it |
| --- | --- |
| How did the recorded lost-time claim rate change from 2020 to 2024? | The annual trend shows claims per 100 person-years for employer-year records with a published rate. |
| Which WCB industries recorded the most lost-time claims? | The claim-volume chart ranks industries by recorded lost-time claim count. |
| Among the 10 industries with the most recorded lost-time claims, which had the highest rates? | The industry rate chart compares claims per 100 person-years within that group, using records with a published rate. |
| Which industries warrant closer review based on claim volume and workforce-adjusted rates? | The two industry charts show where the burden of recorded claims is concentrated and where claim rates are higher within the published-rate subset. |
| Can prior-year workforce exposure and claim status predict a recorded lost-time claim in the following year? | A logistic regression model is evaluated against a majority-class baseline on a held-out 2024 test set. |

## Project Scope

| Component | Scope |
| --- | --- |
| Geography | Alberta, Canada |
| Historical period | Reporting years 2020–2024 |
| Unit of analysis | One employer in one reporting year |
| Historical measures | Recorded lost-time claims, recorded disabling injury claims, person-years worked, and lost-time claims per 100 person-years |
| Industry grouping | Workers’ Compensation Board (WCB) industry codes and names |
| Prediction target | Whether the same employer had at least one recorded lost-time claim in the following year |
| Model evaluation | Development and validation using target years 2021–2023, with target year 2024 held out for final testing |

The project focuses on employer-level claims and workforce exposure. Analysis of fatalities, enforcement activity, individual worker risk, and production deployment is outside its scope. Person-years measure workforce exposure and should be interpreted separately from employee headcount.

## Key Findings

- With all historical filters cleared, the dashboard shows **147,642 recorded lost-time claims**, **242,207 recorded disabling injury claims**, and **8,834,099 person-years worked** over the five reporting years.
- Among records with a published rate, the lost-time claim rate peaked in **2022** and declined through **2024**.
- The public health care grouping that includes Alberta Health Services led the volume chart with **17,589 recorded lost-time claims**. Continuing care facilities had the highest displayed claim rate among the 10 industries ranked by claim volume.
- The predictive model achieved **80.7% accuracy** and **73.8% balanced accuracy** on **11,663 labelled 2024 employer-year records**. The majority-class baseline achieved **71.6% accuracy** and **50.0% balanced accuracy**.

## Dashboard Guide

The one-page Power BI report brings historical claims, industry comparisons, and model evaluation together.

| Visual | What to look for |
| --- | --- |
| Historical KPI cards | Recorded lost-time claims, recorded disabling injury claims, and total person-years worked for the selected years and industries |
| Annual claim rate trend | How lost-time claims per 100 person-years changed over time among records with a published rate |
| Top 10 industries by recorded claims | Which industries account for the largest volumes of recorded lost-time claims |
| Claim rates for the 10 highest-volume industries | How the same industries compare after accounting for workforce exposure in the published-rate subset |
| 2024 model performance cards | Model accuracy, baseline accuracy, and balanced accuracy |
| 2024 confusion matrix | Correct predictions, missed claims, and false alerts |

Use the **Industry Name** and **Reporting Year** slicers to explore the historical visuals. The model section represents the full held-out 2024 evaluation sample.

For rate comparisons, eligible claim counts are divided by the sum of person-years for the same eligible records and multiplied by 100. This gives records with greater workforce exposure more weight in the combined rate.

## Files and Data Sources

| File | Where to get it | What it does |
| --- | --- | --- |
| `Alberta_Workplace_Injury_Dashboard.pbit` | [Download the Power BI template](Alberta_Workplace_Injury_Dashboard.pbit) | Contains the report layout, DAX measures, data model, and Power Query transformations |
| `2024_ohs-employer-record-open-data.xlsx` | [Download the official Government of Alberta Excel workbook](https://open.alberta.ca/dataset/a2772d8c-48be-4d39-bcf2-dafca456d724/resource/fb8cd062-039a-4f4f-b012-a4220fdc8a67/download/2024_ohs-employer-record-open-data.xlsx) | Supplies the employer injury records for historical analysis and modelling |
| `employer-records-open-data-fields.docx` | [Download the official data dictionary](https://open.alberta.ca/dataset/a2772d8c-48be-4d39-bcf2-dafca456d724/resource/bd81bc8b-b251-4a17-99e7-444e19618e35/download/employer-records-open-data-fields.docx) | Explains source fields and how to interpret them |
| `claim_model_2024_test_results.csv` | Use the repository copy if available, run the notebook, or recreate it from the four rows below | Supplies aggregated results for the 2024 model visuals |
| `alberta_injury_prediction.ipynb` | Open the notebook in this repository if included | Contains the Python model development and evaluation workflow |
| `claim_model_2021_2022.csv` and `claim_model_2023_2024.csv` | Recreate the files from the Power Query model table using the instructions below | Supply the labelled employer-year records used by the notebook |

The Government of Alberta publishes the source workbook under the **Open Government Licence – Alberta**. The three CSV files are derived project files. See the [official Employer Records dataset](https://open.canada.ca/data/en/dataset/a2772d8c-48be-4d39-bcf2-dafca456d724) and the [Alberta employer records guide](https://www.alberta.ca/employer-records-using-database).

## Open the Power BI Template

1. Install [Power BI Desktop](https://www.microsoft.com/en-us/download/details.aspx?id=58494) on Windows.
2. Download the `.pbit` file and the official Excel workbook from the links above. Download `claim_model_2024_test_results.csv` if it is included in the repository, or create it using the CSV block below.
3. Put the three files in a folder on your computer. Open `Alberta_Workplace_Injury_Dashboard.pbit` in Power BI Desktop.
4. If Power BI prompts you for file paths, enter the full local paths to your Excel workbook and CSV. If the report still points to the original author’s computer, open **Home → Transform data**.
5. In Power Query, find the queries that read the workbook and the results CSV. For each one, use the gear icon beside the **Source** step to select the corresponding file. If the gear icon is unavailable, try **Data source settings → Change Source**. You can also update the path in the Source formula while preserving the rest of the expression.
6. If Power Query reports an error on the Excel **Navigation** step, check that it points to the worksheet or table containing the employer injury records. The subsequent steps expect the original injury fields.
7. Select **Close & Apply**. In Report view, clear the Industry Name and Reporting Year slicers to see the full historical view. Check that the four cells in the 2024 confusion matrix sum to **11,663**.
8. Save the populated report as a local `.pbix` file.

The `.pbit` stores the report structure and queries. The Excel file supplies historical data, and the results CSV populates the 2024 model visuals. You only need Python if you want to rerun the model. See [Microsoft’s guide to Power BI report templates](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-templates).

### Recreate the 2024 Results CSV

Copy these five lines into a plain-text editor and save the file as `claim_model_2024_test_results.csv` using UTF-8. The first line contains the column headers, and the remaining lines reproduce the four published confusion matrix counts.

```csv
Actual Outcome,Predicted Outcome,Employer-Year Count
Claim,Claim,7495
Claim,No Claim,857
No Claim,Claim,1395
No Claim,No Claim,1916
```

## Data Preparation

1. **Inspect the source in Excel.** Review the employer injury worksheet and examine how blanks and zeroes appear in the lost-time claim count and rate fields.
2. **Clean the data in Power Query.** Promote headers, assign data types, and rename fields for readability. Keep reporting year as a whole number and employer ID as text.
3. **Validate the employer-year key.** Group the source by Employer ID and Reporting Year to identify repeated pairs. In the model base, remove identical rows across the selected analytical fields and verify that each employer-year pair appears once.
4. **Create the claim flag.** Assign `1` when a positive claim count is recorded. Infer `0` when the count is blank and the published rate is zero. Keep uncertain outcomes blank.
5. **Match each record to the following year.** Add one to Reporting Year to create Target Year. Match each record to the same employer in that target year and use the matched claim flag as the prediction target. Retain records with a labelled target for modelling. Keep missing prior-year predictor values for the Python preprocessing step.
6. **Build the industry lookup.** Use one lookup row per WCB industry code so the dashboard can display industry names without multiplying employer-year records.

## Predictive Model

The model uses **prior-year person-years worked** and **prior-year lost-time claim status** to predict whether the employer has a recorded lost-time claim in the following year. The scikit-learn pipeline applies median imputation with missingness indicators, standardization, and logistic regression with balanced class weights. The preprocessing steps are fitted on the applicable training data.

| Stage | Target years | Labelled employer-year records |
| --- | --- | ---: |
| Initial training | 2021–2022 | 22,715 |
| Validation | 2023 | 11,654 |
| Final training after validation | 2021–2023 | 34,369 |
| Held-out test | 2024 | 11,663 |

The baseline predicts the most common training outcome, **claim**, for every row. Balanced accuracy averages the model’s recall for the claim class and its recall for the no-claim class, so each class contributes equally to that metric.

### 2024 Test Results

| Metric | Majority-class baseline | Logistic regression |
| --- | ---: | ---: |
| Accuracy | 71.6% | **80.7%** |
| Balanced accuracy | 50.0% | **73.8%** |

| Actual outcome | Predicted no claim | Predicted claim |
| --- | ---: | ---: |
| No claim | 1,916 | 1,395 |
| Claim | 857 | 7,495 |

The model correctly identified **89.7%** of labelled claim cases and **57.9%** of labelled no-claim cases. On the held-out sample, it missed **857** recorded claim cases and raised **1,395** false alerts. These counts show how classification errors are distributed across the two outcomes.

## Reproduce the Python Analysis

1. Open the **Claim Model Training Data** query after connecting the Excel source.
2. Export the labelled rows by **Target Year**, keeping the original field names and row values. Save target years 2021–2022 as `claim_model_2021_2022.csv` and target years 2023–2024 as `claim_model_2023_2024.csv`. The exports should have **22,715** and **23,317** data rows, respectively.
3. Place both CSVs in the same folder as `alberta_injury_prediction.ipynb`.
4. Install the notebook dependencies in your Python environment.

   ```bash
   python -m pip install pandas scikit-learn jupyter
   ```

5. Open the notebook in Jupyter or VS Code, select that Python environment, and run the cells from top to bottom.
6. Verify that the combined dataset has **46,032** labelled rows, including **11,663** for target year 2024. Use the generated `claim_model_2024_test_results.csv` to refresh the Power BI model visuals.

## Interpretation and Limitations

- **Coverage.** The source reflects claims in Alberta’s WCB employer records. The totals represent the records included in the project’s source and filters.
- **Unknown outcomes and inferred zero labels.** Some rows lack a recorded count and a usable published rate. The project infers a zero label from a published zero rate when the count is blank. Employer-years without usable labels are excluded from the model evaluation, which may underrepresent smaller employers with no recorded claims. The test metrics apply to the labelled sample.
- **Published-rate subset.** The historical rate visuals use records with a published rate. Coverage can vary by year or industry, so differences in the rates can reflect both claim patterns and which records had usable data.
- **Employer overlap across years.** The split measures performance on later outcomes. Employers can appear in multiple years, so evaluating performance on entirely new employers would require a separate employer-level holdout.
- **Industry comparisons.** Claim volume depends partly on workforce exposure. Rates help account for exposure within the covered records. Explaining differences would require additional information about workplace hazards, work activities, and safety controls.
- **Intended use.** The model is a portfolio demonstration of time-based evaluation on historical records. Operational use would require validation on newer data, analysis of coverage across employer sizes and industries, and a review of how false alerts and missed claims would affect decisions.

## Author

Damian Ozobokeme
