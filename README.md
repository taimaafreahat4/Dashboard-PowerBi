# Road Accidents Analysis in Jordan

This DA 460 Data Visualization project at Yarmouk University explores where and when road accidents were recorded in Jordan and what the records show about driver behavior, vehicles, and road conditions. We first prepared and analyzed the traffic accident data, then built a Power BI report to present the findings.

## 1. Data source and scope

The source dataset contains **73,095 accident reports** with fields for accident type, date and time, city, driver age and sex, vehicle type, recorded driver error, weather, lighting, road conditions, injuries, and fatalities. The records come from Jordan’s Central Traffic Department, Public Security Directorate.

The dataset covers **January, June, and September 2018**. Month and season comparisons describe the sampled periods. [Dataset of Jordanian Road Traffic Accidents Reports, Mendeley Data, Version 1](https://data.mendeley.com/datasets/r6db558376/1)

## 2. Data preparation and analysis

We checked for missing values and duplicates, retained **Unknown** as a category where applicable, corrected column names, and standardized inconsistent category labels. We converted date and time fields, derived fields for time-based analysis, and grouped drivers by age.

We compared accident counts by city, accident type, vehicle type, and recorded driver error. We then explored how counts varied by weekday and hour, and examined injuries and fatalities alongside the accident counts.

### Key findings

- **Location:** Amman had the highest recorded accident count.
- **Accident and vehicle types:** Collisions were the most common accident type, and passenger vehicles appeared most frequently among vehicle categories.
- **Driver behavior:** Traffic rule violations were the most frequently recorded driver error, followed by tailgating.
- **Timing:** Thursday had the highest recorded weekday count. The hourly analysis showed a concentration from late afternoon to early evening.
- **Road and weather conditions:** Clear weather, dry roads, and daylight accounted for the largest recorded counts in their respective categories.

These comparisons use recorded accident counts. Traffic volume and driving exposure would be needed to estimate and compare accident risk across groups and conditions.

## 3. Power BI report

We used the prepared data to build five report pages. KPI cards summarize accident counts, injuries, fatalities, and average speed. Charts, a heatmap, and maps let readers explore the patterns behind those metrics.

| Report page | What it shows |
| --- | --- |
| Road Accidents Overview | Headline KPIs, common driver errors, accident and vehicle categories, hourly counts, and a city summary. |
| Temporal Trend Analysis | Patterns by month, weekday, and hour, with a heatmap showing how weekday and hour overlap. |
| Driver and Vehicle Analysis | Comparisons by age group, sex, and license type, plus a chart of speed and casualties by accident type. |
| Road, Weather, and Severity Analysis | A city map and breakdowns by road surface, weather, lighting, and recorded speed. |
| Jordan Traffic Accidents Overview | A summary of injuries and fatalities, city rankings, driver demographics, and monthly accident counts. |

[Open the project files on Google Drive](https://drive.google.com/drive/folders/1RFmWavwOS9hsyPGRMoJL2feSIQH8KH1G)

### Report screenshots

<img width="972" height="554" alt="Power BI report screenshot 1" src="https://github.com/user-attachments/assets/dd639fb0-1fa5-470f-885d-5152ddbd7e6e" />

<img width="965" height="543" alt="Power BI report screenshot 2" src="https://github.com/user-attachments/assets/6eb31344-3dda-4189-8f35-8330cdc4952b" />

<img width="965" height="550" alt="Power BI report screenshot 3" src="https://github.com/user-attachments/assets/4706b555-b53d-4c27-83ce-2e084447e82d" />

<img width="969" height="553" alt="Power BI report screenshot 4" src="https://github.com/user-attachments/assets/7fbd764f-3b16-4d4d-bdbd-1c40b32b67b5" />

## Project team

Bara’a Abd-Alghani, Taimaa Al-Freahat, Sana Bassam Al-Manshawi, Nairos Nasir Abd, and Shahed Nazzal. Course instructor: Dr. Zeyad Hailat.
