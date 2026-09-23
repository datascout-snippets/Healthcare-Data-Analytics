# Hospital Emergency Room Visit Analytics

Dashboard analyzing 9,216 emergency room visits to surface patient demographics, wait-time patterns, and service quality gaps.

## Objective
Hospitals track ER visits for compliance, but the raw logs don't say much on their own. This dashboard was built to answer: who's coming into the ER, when, and how well are they being served?

## Tools
Power BI

## What's in the dashboard
- Headline: 9,216 total patients visited; 50.04% admitted vs 49.96% not admitted (almost an even split)
- Avg. satisfaction score: 5.47 — but 75.10% of visits went unrated, which is itself a finding worth flagging
- Avg. wait time: 35.26 minutes
- Referral split: 41.41% referred vs 58.59% walk-in
- Patients by department referral: the largest single bucket is "None" (5,400 — i.e. no formal referral), followed by General Practice (1,840), Orthopedics (995), and smaller volumes across Physiotherapy, Cardiology, Neurology, Gastroenterology, and Renal
- Weekday vs weekend volume: 6,574 weekday visits vs 2,642 weekend — the ER is roughly 2.5x busier on weekdays
- Patients by age group: Adults dominate (7,106), followed by much smaller counts for Middle Childhood, Teenager, Early Childhood, and Infancy
- Year-over-year growth: 4,338 visits (2019) → 4,878 visits (2020)
- Gender split: 51.1% male, 48.7% female, 0.3% unknown
- A heatmap of average wait time by patient race × age group, used to spot whether any demographic group is waiting disproportionately longer

## Key findings
- Satisfaction data is mostly missing (75% unrated) — before drawing conclusions from the 5.47 average, the data collection process itself needs fixing
- ER volume is adult-dominated and weekday-heavy, which should inform staffing schedules
- The race × age-group wait-time heatmap is the most actionable view — it's designed to catch equity gaps in service time that a single average would hide

## Files
- `hospital_er_dashboard.pbix`
- Screenshot included in this folder
