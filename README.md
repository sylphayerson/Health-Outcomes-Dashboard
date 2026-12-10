# Health Outcomes & Treatment Cost Dashboard

An interactive Power BI dashboard that turns 100 patient records into clear answers: who gets better, what treatment costs, and where the money goes.

## Table of Contents

[About This Project](#about-this-project)

[What the Data Shows](#what-the-data-shows)

[Dashboard Pages](#dashboard-pages)

[How I Built It](#how-i-built-it)

[Tools Used](#tools-used)

[Contact](#contact)

![Health Overview](01-health-overview.jpg)

## About this project

Hospital managers need to know which treatments work and where costs build up. This dashboard looks at patient records from January to June 2025 and shows how outcomes and treatment costs differ across health conditions, treatment types, regions and age groups. All costs are in Naira (₦).

I built it as my final project for the Data Analysis course, and I'm using it to show how I turn raw health data into decisions.

## What the data shows

- **Only 29% of patients improved.** Another 37% stayed stable, and 34% got worse.
- **Monitoring works best (41% improved).** Lifestyle Change works least (14%) yet costs the most per patient, at ₦59,856.
- **Outcomes vary sharply by condition.** Cancer has the best improvement rate (47%), while none of the 10 Hypertension patients improved.
- **Rural patients drive the cost.** They make up 41% of total spending (₦2.09M) and have the highest average cost.
- **Older rural patients stand out.** Rural patients aged 66+ account for ₦803K of that age group's ₦890K total.
- **Arthritis is the most expensive per patient** at ₦66,020, which is 28% above the ₦51,382 average. Diabetes is the most common condition (20% of patients).
- **Women improved more than men.** 32% of women improved versus 26% of men, even though average cost was almost identical.
- **Worse outcomes cost more.** Patients who got worse cost about 13% more on average (₦54,941) than those who improved (₦48,562).

![Deeper Insights](02-deeper-insights.jpg)

## Dashboard pages

| Page | What you'll find |
|---|---|
| Health Overview | KPI cards, 4 slicers and 5 charts |
| Deeper Insights | Improvement rate by treatment, outcomes by condition, cost by age group and region |
| Contact Me | Profile and contact buttons |

## How I built it

- Cleaned the data in Power Query: fixed the dates, added a patient ID and checked for missing values and duplicates.
- Wrote DAX measures for improvement rate, average cost per patient and most common condition.
- Added slicers, navigation buttons and bookmarks so the dashboard is easy to explore.
- Used a navy and teal theme, with green, amber and red reserved for improved, stable and worsened outcomes.

## Tools used

Power BI · Power Query · DAX · Excel · GitHub

To explore it yourself, download `Health_Outcomes_Dashboard.pbix` and open it in Power BI Desktop.

## Contact

**Sylph Yawa Ayerson**: Business Administration and Health Science student with data analysis training, aiming for a management career in the health sector.

- Email: sylphyawaayerson004@gmail.com
- Phone: +233 547975824
- LinkedIn: [linkedin.com/in/sylph-yawa-ayerson](https://www.linkedin.com/in/sylph-yawa-ayerson)
- GitHub: [github.com/sylphayerson](https://github.com/sylphayerson)

![Contact Me](03-contact-me.jpg)

