# Road Accidents Analysis in Jordan

This DA 460 Data Visualization project at Yarmouk University explores where and when road accidents were recorded in Jordan and what the records show about driver behavior, vehicles, and road conditions. We first prepared and analyzed the traffic accident data, then built a Power BI report to present the findings.

## 1. Data source and scope

The source dataset contains **73,095 accident reports** with fields for accident type, date and time, city, driver age and sex, vehicle type, recorded driver error, weather, lighting, road conditions, injuries, and fatalities. The records come from Jordan’s Central Traffic Department, Public Security Directorate.

The dataset covers **January, June, and September 2018**. Month and season comparisons describe the sampled periods. [Dataset of Jordanian Road Traffic Accidents Reports, Mendeley Data, Version 1](https://data.mendeley.com/datasets/r6db558376/1)

## 2. Data preparation

1. **Check missing and unknown values.** We reviewed incomplete fields and kept meaningful categories such as `Unknown` for driver sex so those records could still be included in the overall counts.
2. **Check for duplicates.** We reviewed repeated rows to avoid counting duplicate records in the analysis.
3. **Fix data types.** We converted the date field to a date/time type and used the recorded time to extract the hour of each accident.
4. **Standardize labels.** We corrected column names such as `Road Proerties` and standardized category values such as `male` and `Male` before grouping records.
5. **Create analysis fields.** We derived day, month, and year from the date and grouped driver ages into bands such as 26–35 and 36–45. These fields supported comparisons by time and age group.

## 3. Exploratory data analysis

We started by counting records within each category to see where accidents were concentrated. We then compared time periods, driver and vehicle groups, and road conditions. Where the report includes injury and fatality measures, we examined those outcomes alongside accident counts.

| Analysis | What we did | What we found |
| --- | --- | --- |
| Accident type and severity | Compared accident counts by type and looked separately at severe injuries by type. | Collisions made up the largest share of recorded accidents and severe injuries. |
| Geographic distribution | Ranked cities by accident count and compared injuries and fatalities in the city summaries. | Amman recorded the most accidents, ahead of Irbid and Zarqa. |
| Recorded driver mistakes | Grouped accident records by driver error and ranked the most common categories. | Traffic rule violations ranked first, followed by tailgating. |
| Driver demographics | Compared accident involvement by sex and by age band, then cross-tabulated accident type by age group. | Male drivers accounted for most recorded cases. The 26–35 age group had the highest recorded involvement, followed by 36–45. |
| Vehicle involvement | Compared how often different vehicle types appeared in the accident records. | Passenger vehicles appeared most frequently. |
| Monthly and weekly trends | Compared counts across the sampled months and across weekdays. We also cross-tabulated weekday and hour to see when counts clustered. | Counts varied across the sampled months. Thursday had the highest weekday count and Monday had the lowest. The weekday-by-hour heatmap highlighted roughly 4–7 p.m. |
| Weather, road surface, and lighting | Compared accident counts under different conditions and grouped recorded speeds to see their distribution. | Most records were in clear weather, on dry roads, and in daylight. Recorded speeds were concentrated around 40–60 km/h. |

The comparisons describe accident involvement in the available records. Estimating relative risk would require additional information, such as traffic volumes or distance driven by group and condition. The three sampled months also limit conclusions about full-year trends.

## 4. Power BI report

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

## Full project report

[Download the Word report](docs/Jordan-Road-Accidents-Analysis.docx?raw=true) for the research questions, preparation steps, figures, detailed explanations of the five Power BI pages, and road safety recommendations.

## Project team

Bara’a Abd-Alghani, Taimaa Al-Freahat, Sana Bassam Al-Manshawi, Nairos Nasir Abd, and Shahed Nazzal. Course instructor: Dr. Zeyad Hailat.
