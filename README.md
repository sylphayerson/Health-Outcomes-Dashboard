# Health Outcomes & Treatment Cost Dashboard

An interactive **Power BI dashboard** that analyses 100 patient records (January – June 2025) to show how health outcomes and treatment costs differ across conditions, treatments, regions and age groups. All costs are in **Naira (₦)**.

![Health Overview](images/01-health-overview.jpg)

## Business Questions

- Which health conditions are most common, and which cost the most to treat?
- How many patients improve, stay stable or get worse after treatment?
- Which treatment types deliver the best outcomes, and are they worth the cost?
- Do outcomes and costs differ by region, age group or gender?

## Dashboard Pages

| Page | What it shows |
|---|---|
| **1. Health Overview** | 5 KPI cards, 4 slicers (Region, Gender, Age Group, Health Condition) and 5 visuals: patients by condition, treatment outcomes, patients by age group, average cost by treatment type, total cost by region |
| **2. Deeper Insights** | 3 visuals: improvement rate by treatment type, outcome mix by health condition, total cost by age group and region |
| **3. Contact Me** | Professional profile and clickable contact buttons |

Navigation buttons and bookmarks sit at the top of every page, and the slicers stay in sync between pages 1 and 2.

![Deeper Insights](images/02-deeper-insights.jpg)

## Key Insights

| # | Insight | Evidence |
|---|---|---|
| 1 | **Diabetes is the most common condition** | 20 of 100 patients (20%), ahead of Obesity and Cancer (17 each) |
| 2 | **Cancer and Diabetes drive the highest total cost** | ₦871,349 and ₦871,099, about 17% of total spend each, even though Cancer has fewer patients |
| 3 | **Arthritis is the most expensive per patient** | Average ₦66,020, which is 28% above the overall average of ₦51,382. Asthma is cheapest at ₦38,365 |
| 4 | **Only 29% of patients improved** | 37% stayed stable and 34% worsened, so about one in three got worse |
| 5 | **Monitoring has the best improvement rate (41%)** | Lifestyle Change has the lowest (14%) while costing the most per patient (₦59,856 vs ₦47,301 for Monitoring) |
| 6 | **Outcomes vary sharply by condition** | Cancer has the best improvement rate (47%); no Hypertension patient improved (0 of 10); 55% of Asthma patients worsened |
| 7 | **Children (0-17) are the largest patient group** | 29 patients (29%) and the highest total cost at ₦1.43M. Ages 36-50 have the highest average cost (₦62,287) |
| 8 | **Rural patients account for the most cost** | 37 patients and ₦2.09M (41% of spend), with the highest average cost (₦56,536) |
| 9 | **Gender is balanced, but women improve more** | 50 women and 50 men with near-identical average cost; 32% of women improved vs 26% of men |
| 10 | **Worsened cases cost more** | Average ₦54,941 for patients who worsened vs ₦48,562 for those who improved (about 13% higher) |
| 11 | **Older rural patients carry the cost of their age group** | Rural patients aged 66+ account for ₦803K of that group's ₦890K total (90%) |

## Data

| | |
|---|---|
| **Source** | `Health_Dataset.csv` (100 rows, 8 columns) |
| **Period** | 1 January 2025 – 28 June 2025 |
| **Fields** | Date, Health Condition, Age Group, Gender, Region, Treatment, Outcome, Treatment Cost |

### Data cleaning

1. Checked for missing values, duplicate rows and stray spaces: none found.
2. Converted dates from `dd-mm-yy` text to proper dates (`yyyy-mm-dd`).
3. Added a unique `Patient ID` for each record.
4. Added a `Month Start` column for time-based analysis.
5. Sorted the records by date and saved the result as `Health_Dataset_Cleaned.csv`.

## DAX Measures

| Measure | Purpose |
|---|---|
| `Total Patients` | Number of patient records |
| `Total Treatment Cost` | Sum of treatment cost (₦) |
| `Avg Cost per Patient` | Average treatment cost (₦) |
| `Improvement Rate` | Share of patients whose outcome was "Improved" |
| `Most Common Condition` | Condition with the most patients in the current selection |

## Tools

Power BI Desktop · Power Query · DAX

## Repository Structure

```
health-outcomes-dashboard/
├── README.md
├── Health_Outcomes_Dashboard.pbix
├── data/
│   ├── Health_Dataset.csv
│   └── Health_Dataset_Cleaned.csv
└── images/
    ├── 01-health-overview.jpg
    ├── 02-deeper-insights.jpg
    └── 03-contact-me.jpg
```

## How to Open

1. Download `Health_Outcomes_Dashboard.pbix` from this repository.
2. Open it in **Power BI Desktop** (free for Windows).
3. Use the slicers at the top and the navigation buttons to explore each page.

## About Me

**Sylph Yawa Ayerson**: Business Administration and Health Science student with data analysis training (Tech Anchor Innovations), aiming for a management career in the health sector.

- Email: sylphyawaayerson004@gmail.com
- Phone: +233 547975824
- LinkedIn: [linkedin.com/in/sylph-yawa-ayerson](https://www.linkedin.com/in/sylph-yawa-ayerson)
- GitHub: [github.com/sylphayerson](https://github.com/sylphayerson)
