# Larry Onyango

**Monitoring, Evaluation, Accountability and Learning (MEAL) · Research and data analytics**  
Nairobi, Kenya · [LinkedIn](https://linkedin.com/in/larry-onyango-96a205129/)

I help programme teams check the quality of their data, track outcomes and evaluate impact. My work spans public health, agriculture and development research. I have worked independently in data analysis since 2016 and hold a BSc in Agricultural Economics and Resource Management from Egerton University (2014).

## Featured projects

| Project | Question explored |
|---|---|
| [1. Kenya Vegetable Markets Panel](https://github.com/Mclarroh/kenya-vegetable-panel) | How much does vegetable consumption change when the same households are followed over three rounds? |
| [2. Kenya Development Impact Analytics](https://github.com/Mclarroh/kenya-development-impact-analytics) | How did household welfare change across programme and comparison groups? |
| [3. AgriSurvey Analytics Pipeline](https://github.com/Mclarroh/AgriSurvey-Analytics-Pipeline) | How can survey teams turn raw farm records into maps and reports? |
| [4. DHIS2 MEAL Data Quality Analytics](https://github.com/Mclarroh/DHIS2-MEAL-Data-Quality-Analytics) | Which child health records need a closer look? |
| [5. East Africa Malaria Analytics](https://github.com/Mclarroh/east-africa-malaria-analytics) | How did malaria incidence change across eight countries? |

### 1. Kenya Vegetable Markets Panel

In this independent simulation, all 1,500 household interviews were completed in the final round, yet only **1,244 original households** returned. The other 256 interviews were replacements. Counting those interviews as returning households would hide attrition.

I used Python and R to analyse 6,480 interviews across three rounds, covering households, 600 vendors and 60 market intermediaries. I linked returning respondents, checked for selective nonresponse and estimated paired changes with market-clustered bootstrap intervals. The Power BI pages show both the full interview sample and changes among matched respondents.

[View repository](https://github.com/Mclarroh/kenya-vegetable-panel) · [Power BI dashboards](https://github.com/Mclarroh/kenya-vegetable-panel#power-bi-dashboards) · [Analysis plan](https://github.com/Mclarroh/kenya-vegetable-panel/blob/main/docs/methods.md) · [Indicator matrix](https://github.com/Mclarroh/kenya-vegetable-panel/blob/main/outputs/indicators.csv)

[![Power BI household dashboard showing 82.9% retention and a paired increase of 0.35 vegetable consumption days per week](https://raw.githubusercontent.com/Mclarroh/kenya-vegetable-panel/main/powerbi/screenshots/households.webp)](https://github.com/Mclarroh/kenya-vegetable-panel#households)

### 2. Kenya Development Impact Analytics

I simulated a climate-smart agriculture programme in Bungoma, Kitui, Nyeri and Siaya. Using 1,200 synthetic records for 600 participants at baseline and endline, I checked the data in Python, estimated differences in welfare trends in R using difference-in-differences and presented the results in Power BI.

[View repository](https://github.com/Mclarroh/kenya-development-impact-analytics) · [Methodology](https://github.com/Mclarroh/kenya-development-impact-analytics/blob/main/docs/methodology.md) · [Data dictionary](https://github.com/Mclarroh/kenya-development-impact-analytics/blob/main/docs/data_dictionary.md)

![Impact Evaluation Power BI dashboard](https://raw.githubusercontent.com/Mclarroh/kenya-development-impact-analytics/main/dashboard/screenshots/impact-evaluation.PNG)

<details>
<summary>View the household welfare dashboard</summary>

![Household Welfare Power BI dashboard](https://raw.githubusercontent.com/Mclarroh/kenya-development-impact-analytics/main/dashboard/screenshots/household-welfare.PNG)

</details>

### 3. AgriSurvey Analytics Pipeline

I built a Python workflow to validate agricultural survey responses, compare farm characteristics and generate Word reports. The Folium map shows 146 simulated survey locations in central Kenya. All records and coordinates are fictional.

[View repository](https://github.com/Mclarroh/AgriSurvey-Analytics-Pipeline) · [Full-size map](https://github.com/Mclarroh/AgriSurvey-Analytics-Pipeline/blob/main/docs/images/farmer-gps-map.svg) · [Interactive map file](https://github.com/Mclarroh/AgriSurvey-Analytics-Pipeline/blob/main/outputs/farmers_map.html)

![AgriSurvey map showing 146 synthetic GPS survey positions across central Kenya counties](https://raw.githubusercontent.com/Mclarroh/AgriSurvey-Analytics-Pipeline/main/docs/images/farmer-gps-map.svg)

<details>
<summary>View five survey charts covering farmers, crops, yields and income</summary>

**Farmer age distribution**  
![Farmer age distribution](https://raw.githubusercontent.com/Mclarroh/AgriSurvey-Analytics-Pipeline/main/outputs/01_age_distribution.png)

**Farm-size distribution**  
![Farm-size distribution](https://raw.githubusercontent.com/Mclarroh/AgriSurvey-Analytics-Pipeline/main/outputs/02_farm_size_distribution.png)

**Main crops reported**  
![Main crops reported](https://raw.githubusercontent.com/Mclarroh/AgriSurvey-Analytics-Pipeline/main/outputs/03_main_crops.png)

**Yield by fertiliser use**  
![Yield by fertiliser use](https://raw.githubusercontent.com/Mclarroh/AgriSurvey-Analytics-Pipeline/main/outputs/04_yield_by_fertilizer.png)

**Farm size and estimated income**  
![Farm size versus estimated income](https://raw.githubusercontent.com/Mclarroh/AgriSurvey-Analytics-Pipeline/main/outputs/05_size_vs_income.png)

</details>

### 4. DHIS2 MEAL Data Quality Analytics

In the Sierra Leone DHIS2 public demo, I reviewed two validation alerts for Ngelehun CHC and built a dashboard for vaccination and child nutrition. I also used Python to retrieve 15 aggregate vaccine observations through the DHIS2 API. The alerts flag records for review. Confirming an error would require checking the source registers.

[View repository](https://github.com/Mclarroh/DHIS2-MEAL-Data-Quality-Analytics) · [Validation results](https://github.com/Mclarroh/DHIS2-MEAL-Data-Quality-Analytics/blob/main/evidence/01_DHIS2_Validation_Results.png) · [Recommended follow-up](https://github.com/Mclarroh/DHIS2-MEAL-Data-Quality-Analytics/blob/main/evidence/08_DHIS2_Data_Quality_Recommendations.png)

![DHIS2 demo dashboard showing PCV doses, weight for age and data quality notes](https://raw.githubusercontent.com/Mclarroh/DHIS2-MEAL-Data-Quality-Analytics/main/evidence/07_DHIS2_MEAL_Dashboard.png)

### 5. East Africa Malaria Analytics

I analysed 200 country-year observations from WHO estimates covering 2000–2024. In Kenya, estimated annual malaria incidence fell from **220.26 to 74.17 cases per 1,000 people at risk**. The Streamlit dashboard lets readers compare countries on a Plotly map and explore annual trends and their uncertainty. These comparisons alone cannot establish what caused the changes.

[View repository](https://github.com/Mclarroh/east-africa-malaria-analytics) · [Explore the interactive dashboard](https://east-africa-malaria-analytics.streamlit.app/) · [Data and model validation](https://github.com/Mclarroh/east-africa-malaria-analytics/blob/main/MALARIA_DATA_VALIDATION_REPORT.md)

![Malaria incidence was lower in 2024 than in 2000 in all eight countries. Kenya recorded the largest percentage decline at 66.33%.](https://raw.githubusercontent.com/Mclarroh/Mclarroh/main/assets/malaria-incidence.svg)

---

## Technical toolkit

| Area | Tools and methods |
|---|---|
| Programming & analysis | Python, R, SQL, pandas, NumPy, SciPy, DHIS2 Web API |
| Statistics & evaluation | SPSS, Stata, regression, Difference-in-Differences, hypothesis testing |
| Business intelligence | Power BI, Tableau, Excel, Plotly, Streamlit |
| Digital data collection | SurveyCTO, KoboToolbox, ODK, Google Forms |
| Qualitative research | NVivo, MAXQDA, ATLAS.ti |
| Spatial analysis | QGIS, Folium |
| Workflow | Git, GitHub, VS Code, Microsoft Project |

## Professional focus

MEL/MEAL systems · Research and evaluation · Data quality assurance · Statistical analysis · Impact measurement · Data visualisation and reporting

## Let's connect

I welcome conversations with organisations, research teams and professionals working in monitoring and evaluation, development research, data analytics and evidence-informed decision-making.

**LinkedIn:** [linkedin.com/in/larry-onyango-96a205129](https://linkedin.com/in/larry-onyango-96a205129/)

---

<sub>GitHub portfolio: [github.com/Mclarroh](https://github.com/Mclarroh) · Nairobi, Kenya</sub>
