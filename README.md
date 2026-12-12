# Hospital ER Visit Analytics

**Where do emergency-room visits come from, how long do patients wait, and where are the data gaps?**

A Power BI dashboard analysing 9,216 emergency-room visits.

![Hospital ER dashboard](Analytics%20Dashboard/Hospital%20Data%20Dashboard.jpg)

## Business question

A hospital wants to understand visit volume, referral sources, waiting times and patient satisfaction, and to find where its data is incomplete.

## Dataset

- **Source:** Hospital ER dataset (`Resources/Hospital ER.csv`)
- **Size:** 9,216 visits, 11 columns (date, patient demographics, wait time, satisfaction score, admission flag, department referral)

## Key findings

- **58.6% of patients arrived with no formal referral**, so most visits are not tracked back to a referring department.
- **Visit volume grew 12.4% year on year** from 2019 to 2020.
- The analysis surfaced **gaps in referral tracking and satisfaction data capture**, which limit what the hospital can measure.

## Tools

Power BI (DAX measures), Excel (measure documentation).

## Repository structure

```
Analytics Dashboard/
  Hospital Data Dashboard.jpg
  Dashboard/Hospital Data Analytics.pbix    open in Power BI Desktop
  Dashboard/Hospital Data Analytics.pdf     static export
Resources/
  Hospital ER.csv
  DAX Measures and Calculations.xlsx
```

## Author

Gyan Prakash Patra · [LinkedIn](https://www.linkedin.com/in/gyan-prakash-patra-037671141/) · patra.gyanprakash@gmail.com
