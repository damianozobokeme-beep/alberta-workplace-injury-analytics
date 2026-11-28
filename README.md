# Alberta Workplace Injury Trends and Prediction

This project examines Alberta workplace injury claims from 2020 to 2024 and tests whether prior-year employer records can predict a recorded lost-time claim in the following year. It combines an interactive Power BI report for historical analysis with a Python workflow for model evaluation.

[Open the Power BI template](./Alberta_Workplace_Injury_Dashboard.pbit)

## Dashboard Preview

![Alberta Workplace Injury Trends and Prediction dashboard showing historical claim totals, annual claim rates, industry comparisons, and 2024 model performance]## Dashboard Preview

![Alberta Workplace Injury Trends and Prediction dashboard]<img width="823" height="459" alt="Alberta Workplace injury dashboard Picture" src="https://github.com/user-attachments/assets/b928a876-6221-479c-a7b6-2fcc88313808" />


*The historical visuals show all industries and reporting years. The model section summarizes results for 11,663 labelled employer-year records from the held-out 2024 test set.*

## Business Questions

| Business question | How the project answers it |
| --- | --- |
| How did the lost-time claim rate change from 2020 to 2024? | The annual trend shows lost-time claims per 100 person-years for records with a published rate. |
| Which industries recorded the most lost-time claims? | The claim-volume chart ranks WCB industries by recorded lost-time claim count. |
| Among the 10 industries with the most recorded lost-time claims, which had the highest claim rates? | The industry rate chart compares claims per 100 person-years within that group using records with a published rate. |
| Which industries warrant closer review based on claim counts and rates? | The two industry charts show where claims are concentrated and where rates are highest among the industries compared. |
| How well do prior-year workforce exposure and claim status predict a recorded lost-time claim in the following year? | A logistic regression model is compared with a majority-class baseline on a held-out 2024 test set. |

## Project Scope

| Component | Scope |
| --- | --- |
| Geography | Alberta, Canada |
| Historical period | Reporting years 2020–2024 |
| Unit of analysis | One employer in one reporting year |
| Historical measures | Recorded lost-time claims, recorded disabling injury claims, person-years worked, and lost-time claims per 100 person-years |
| Industry grouping | Workers’ Compensation Board (WCB) industry codes and names |
| Prediction target | Whether the same employer had at least one recorded lost-time claim in the following year |
| Model evaluation | Development and validation using target years 2021–2023, followed by final testing on target year 2024 |

The analysis focuses on employer-level claims and workforce exposure. Fatalities, regulatory enforcement activity, individual worker risk, and production deployment fall outside the project scope. Person-years measure workforce exposure rather than employee headcount.

## Key Findings

- With historical filters cleared, the dashboard shows **147,642 recorded lost-time claims**, **242,207 recorded disabling injury claims**, and **8,834,099 person-years worked** across the five reporting years.
- Among employer-year records with a published rate, the lost-time claim rate peaked in **2022** and declined through **2024**.
- The public health care grouping that includes Alberta Health Services led the volume chart with **17,589 recorded lost-time claims**. Continuing care facilities had the highest displayed rate among the 10 industries ranked by claim volume.
- On **11,663 labelled 2024 employer-year records**, the model achieved **80.7% accuracy** and **73.8% balanced accuracy**. The majority-class baseline achieved **71.6% accuracy** and **50.0% balanced accuracy**.

## Dashboard Guide

| Visual | What it shows |
| --- | --- |
| Historical KPI cards | Recorded lost-time claims, recorded disabling injury claims, and total person-years worked for the selected industries and years |
| Annual claim rate trend | Changes in lost-time claims per 100 person-years among records with a published rate |
| Top 10 industries by recorded claims | Industries with the largest volumes of recorded lost-time claims |
| Claim rates for the 10 highest-volume industries | How those industries compare after accounting for workforce exposure in the published-rate subset |
| 2024 model performance cards | Model accuracy, baseline accuracy, and balanced accuracy |
| 2024 confusion matrix | Correct predictions, missed claims, and false alerts |

Use the **Industry Name** and **Reporting Year** slicers to explore the historical visuals. The model section represents the full held-out 2024 evaluation sample.

For rate comparisons, the dashboard divides eligible claim counts by the total person-years for those same records and multiplies by 100. This gives records with greater workforce exposure more weight in the combined rate.

## Files and Data Sources

| File | Where to get it | Purpose |
| --- | --- | --- |
| `Alberta_Workplace_Injury_Dashboard.pbit` | [Power BI template](./Alberta_Workplace_Injury_Dashboard.pbit) | Contains the report layout, data model, DAX measures, and Power Query transformations |
| `2024_ohs-employer-record-open-data.xlsx` | [Download the official Government of Alberta workbook](https://open.alberta.ca/dataset/a2772d8c-48be-4d39-bcf2-dafca456d724/resource/fb8cd062-039a-4f4f-b012-a4220fdc8a67/download/2024_ohs-employer-record-open-data.xlsx) | Supplies the employer injury records for the historical visuals and model inputs |
| `employer-records-open-data-fields.docx` | [Download the official data dictionary](https://open.alberta.ca/dataset/a2772d8c-48be-4d39-bcf2-dafca456d724/resource/bd81bc8b-b251-4a17-99e7-444e19618e35/download/employer-records-open-data-fields.docx) | Explains the source fields and how to interpret them |
| `claim_model_2024_test_results.csv` | Use the repository copy if available, generate it from the notebook, or recreate it from the four rows below | Supplies the aggregated outcomes for the 2024 model visuals |
| `alberta_injury_prediction.ipynb` | Open the notebook in this repository if included | Contains the Python model development and evaluation workflow |
| `claim_model_2021_2022.csv` and `claim_model_2023_2024.csv` | Recreate them from the Power Query model table using the instructions below | Supply the labelled employer-year records used by the notebook |

The Government of Alberta publishes the source workbook under the **Open Government Licence – Alberta**. The CSV files are derived from the project workflow. See the [official Employer Records dataset](https://open.canada.ca/data/en/dataset/a2772d8c-48be-4d39-bcf2-dafca456d724) and the [Alberta employer records guide](https://www.alberta.ca/employer-records-using-database).

## Open the Power BI Template

1. Install [Power BI Desktop](https://www.microsoft.com/en-us/download/details.aspx?id=58494) on Windows.
2. Download the `.pbit` file and the official Excel workbook. Download `claim_model_2024_test_results.csv` from the repository if available, or create it using the CSV block below.
3. Put all three files in a local project folder. Open `Alberta_Workplace_Injury_Dashboard.pbit` in Power BI Desktop.
4. If the template prompts for file paths, enter the full paths to your local Excel workbook and results CSV.
5. If Power BI shows a file-path error, open **Home → Transform data**. In Power Query, find each query that reads a file. Use the gear icon beside its **Source** step to select the corresponding local file. If the gear is unavailable, try **Data source settings → Change Source**, or update the file path in the Source formula while preserving the rest of the expression.
6. If the Excel query reports an error at the **Navigation** step, check that it points to the worksheet or table containing the employer injury records. The following steps expect the original injury fields.
7. Select **Close & Apply**. Clear the **Industry Name** and **Reporting Year** slicers to see the full historical view. Check that the four cells in the 2024 confusion matrix sum to **11,663**.
8. Save the populated report as a local `.pbix` file.

The `.pbit` stores the report structure and queries. The workbook supplies the historical data, and the CSV populates the 2024 model visuals. Python is only required to rerun the model. See [Microsoft’s Power BI template guide](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-templates).

### Recreate the 2024 Results CSV

Copy the five lines below into a plain-text editor and save the file as **`claim_model_2024_test_results.csv`** using UTF-8. These four data rows reproduce the counts shown in the dashboard.

```csv
Actual Outcome,Predicted Outcome,Employer-Year Count
Claim,Claim,7495
Claim,No Claim,857
No Claim,Claim,1395
No Claim,No Claim,1916
```

## Data Preparation

1. **Inspect the source in Excel.** Review the employer injury records and examine how blanks and zeros appear in the lost-time claim count and rate fields.
2. **Prepare the data in Power Query.** Promote headers, set data types, and rename fields for readability. Keep Employer ID as text and Reporting Year as a whole number.
3. **Validate the employer-year key.** Group the source by Employer ID and Reporting Year to find repeated pairs. In the model base, remove rows that are identical across the selected analytical fields and verify that each employer-year pair appears once.
4. **Create the claim flag.** Assign `1` when a positive claim count is recorded. Infer `0` when the count is blank and the published rate is zero. Leave uncertain outcomes blank.
5. **Match records to the following year.** Set Target Year to Reporting Year plus one. Match each record to the same employer in that target year and use the matched claim flag as the prediction target. Retain rows with a labelled next-year outcome and preserve missing prior-year predictor values for Python preprocessing.
6. **Build the industry lookup.** Use one lookup row per WCB industry code so the report can display industry names without multiplying employer-year records.

## Predictive Model

The model uses **prior-year person-years worked** and **prior-year lost-time claim status** to predict whether the employer has a recorded lost-time claim in the following year. The scikit-learn pipeline applies median imputation with missingness indicators, standardization, and logistic regression with balanced class weights. Preprocessing is fitted using the applicable training data.

| Stage | Target years | Labelled employer-year records |
| --- | --- | ---: |
| Initial training | 2021–2022 | 22,715 |
| Validation | 2023 | 11,654 |
| Final training after validation | 2021–2023 | 34,369 |
| Held-out test | 2024 | 11,663 |

The baseline predicts the most common training outcome, **claim**, for every record. Balanced accuracy averages the correct classification rates for the claim and no-claim groups, giving both groups equal weight.

### 2024 Test Results

| Metric | Majority-class baseline | Logistic regression |
| --- | ---: | ---: |
| Accuracy | 71.6% | **80.7%** |
| Balanced accuracy | 50.0% | **73.8%** |

| Actual outcome | Predicted no claim | Predicted claim |
| --- | ---: | ---: |
| No claim | 1,916 | 1,395 |
| Claim | 857 | 7,495 |

The model correctly identified **89.7%** of labelled claim cases and **57.9%** of labelled no-claim cases. It missed **857** recorded claim cases and raised **1,395** false alerts. These counts show where the model made errors behind the headline accuracy figure.

## Reproduce the Python Analysis

1. Open the **Claim Model Training Data** query after connecting the Excel source.
2. Export the labelled records by **Target Year**, preserving the original field names and row values. Save 2021–2022 as `claim_model_2021_2022.csv` and 2023–2024 as `claim_model_2023_2024.csv`. The exports should have **22,715** and **23,317** data rows, respectively.
3. Place both CSVs beside `alberta_injury_prediction.ipynb`.
4. Install the notebook dependencies in your Python environment.

   ```bash
   python -m pip install pandas scikit-learn jupyter
   ```

5. Open the notebook in Jupyter or VS Code. Select that Python environment and run the cells from top to bottom.
6. Verify that the combined dataset contains **46,032** labelled rows, including **11,663** with target year 2024. Use the generated `claim_model_2024_test_results.csv` to refresh the Power BI model visuals.

## Interpretation and Limitations

- **Data coverage.** The source reflects claims included in Alberta’s WCB employer records. The historical totals depend on the records available in the source and the filters applied in the report.
- **Unknown outcomes and inferred zero labels.** The project infers a zero label from a published zero rate when the recorded claim count is blank. Employer-years without a usable next-year label are excluded from evaluation. This may underrepresent smaller employers with no recorded claims, so the test metrics apply to the labelled sample.
- **Published-rate coverage.** The rate visuals use records with a published rate. If publication coverage varies across years or industries, differences can reflect both claim patterns and which records were available for comparison.
- **Employer overlap across years.** The time-based split evaluates performance on later outcomes. Some employers can appear in both development and test years. A separate employer-level holdout would be needed to measure performance on entirely new employers.
- **Industry comparisons.** Claim volumes are influenced by workforce exposure. Rates help account for exposure within the covered records. Explaining industry differences would require additional information about work activities, hazards, and safety controls.
- **Intended use.** The model is a portfolio demonstration. Operational use would require evaluation on newer data, analysis across employer sizes and industries, and a review of the consequences of missed claims and false alerts.

## Author

Damian Ozobokeme
