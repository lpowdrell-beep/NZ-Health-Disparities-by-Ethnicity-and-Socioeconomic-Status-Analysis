# New Zealand Health: Analysis of Ethnic and Socioeconomic Health Disparities

## Motivation
For this project I took it as my opportunity to do some real data analysis of the health disparities between ethnic and socioeconomic groups. Being someone who is interested in Public Health and specifically the health of New Zealand it's been known for a very long time that these differences between white and brown, and poor and rich communities exist, but I wanted to personally seek out the extent to which specific factors are influenced by these differences. If in the future I hope to remedy these disparities I need to know how to properly use the data to influence this decision-making. 

## Data Source
This data came directly from the New Zealand Ministry of Health's Health survey, with the Methodology report being linked above. On the website it is quoted that: "Information collected through the New Zealand Health Survey supports the development of health services, policy and strategy. Survey data is collected continuously but findings are reported annually. The results provide data for people selected for the survey period from July to June each year." This dataset was the largest of the three linked and labelled Prevalence/mean with the following description: "This file contains the prevalences and means for the total population and subgroups (age group by gender, ethnic group by gender, disability status by gender, neighbourhood deprivation by gender, and health region by gender) for 2025/26 and previous survey years (where available)." I found this dataset by looking through multiple NZ government agencies and finding which one had the most applicable dataset. This Survey publishes raw/unadjusted prevalences separately for ethnicity and deprivation so as not to mask either predictor with the other meaning that my visualisations also reflect this. 

## Data Processing
In terms of data cleaning, I didn't really do anything to the data as it was a mostly present dataset from the government of a first world country with very low corruption (ranked 4th on the CPI index). I did however filter to remove where the rows where flag_for_publishing was "S" because they would have unreliable survey due to small sample sizes. In terms processing I first created a new variable (which I didn't end up using) called breakdown_type that classifies each rows group value into six demographic or geographic categories using case_when and mutate (National Total, Geography (Region), Socioeconomic Deprivation, Ethnicity (Racial), Disability Status, and Age Group). I then choose to drop any useless columns to make the dataset more manageable and keep only the ones I wanted to visualise using the select function (such as publishing flags and sex-specific confidence intervals). I then checked the dimensions and previewed the first six rows of the data to make sure the everything was good.

## Visualisations

### 1. Socioeconomic Deprivation Trends (2011–2024)

<img width="1400" height="865" alt="DeprivationOverTime" src="https://github.com/user-attachments/assets/dd48eed1-2860-4121-896b-b3a12eb4cc59" />

### 2. Ethnic Health Disparities (2024)

<img width="1400" height="865" alt="DisparitiesByEthnicity" src="https://github.com/user-attachments/assets/499600ef-19e8-4a3f-88ef-4e579f03c1a1" />

## Analysis

*For these visualisations keep in mind that it was not possible for me to graph them together with the NZ Health survey data.*
I chose 6 indicators to analyse based on what I believed would be the most informative for my questions around health disparities between different ethnicities and economic groups.

**Demographic Context (Methodology Report):** The NZ Health Survey covers an adult population (15 years and older) of roughly 4.34 million people (4,339,820):

- By Deprivation: Quintile 1 (least deprived) represents about 866,437 adults (19.96%), and Quintile 5 (most deprived) represents about 830,095 adults (19.13%).

- By Ethnicity: European/Other makes up 3,090,472 adults (71.21%), Asian 782,750 (18.04%), Māori 658,445 (15.17%), and Pacific 291,500 (6.72%).

### 1. Socioeconomic Deprivation Trends (2011–2024)
From 2011-2024 not once across these 6 indicators did Quintile 5 (the most economically deprived neighbourhoods) rank above Quintile 1 (the least economically deprived neighbourhoods) showing how economic status (either directly or indirectly) plays a massive role in overall health and addiction rates, with no indicator having convergence over the 13-year period. 

- **Daily Smoking and Vaping:** From the first two graphs we can see some substance substitution taking place with smoking for vaping. Both quintiles show steady long term declines for daily smoking with Q5 dropping sharply from 26.0% in 2011 to 12.9% by 2024, while Q1 declines from 8.8% to 2.4% over the same period. The absolute percentage point gap between the two went from 17.2 points in 2011 to a peak of 23.4 points in 2013 and then down to 10.5 points in 2024 showing high variation in addiction rates that has almost halved overtime, while both Quintiles decreased. For daily vaping both Quintiles began with very low rates in 2015 (when vaping was first introduced) but then increased disproportionately for Q5, climbing to 21.1% by 2024 compared to 7.2% for Q1 (a 13.9 point gap or 2.93x higher). This massive increase in daily vaping largely offset the decline in daily smoking among economically deprived communities. 

- **Self-rated health and Psychological distress:** For mental health (the rate of psychological distress at high or very high) both froups experienced an upward trend from 2011 to 2024. Q5 was markedly higher though rising from 7.6% to 21.4% while Q1 rose from 2.1% to 10.0%. The rate of Self-rated health being poor remained relatively stable over time ranging between 2.8% and 5.3% for Q5, now sitting at 4.0% in 2024, and Q1 ranging between 0.4% (2024) and 1.9% (2022). 

- **Hazardous Drinking and Cannabis use:** Hazardous drinking patterns were only measured from 2016 onward with Q5 peaking at 24.8% (2020) and Q1 at 19.6% (2019), and then dropping past 2020 to 18.9% (Q5) and 15.5% (Q1) in 2024. This turns out to be the smallest relative deprivation gap among the six indicators for 2024. This tells us rates of hazardous drinking aren't heavily related to economic deprivation. When looking at Cannabis use over the past 12 months both groups increased from 2011 to 2024 with Q5 going from 10.4% to 18.1% and Q1 from 4.0% to 12.6% which shows that disparities are highly apparent for illicit substances (or cannabis at the very least). 

### 2. Ethnic Health Disparities (2024)
My second visualisation is a dot plot showing the stratification of these same heath indicators across ethnic groups (for adults in 2024), with Māori and Pacific adults bearing significantly higher burdens on nearly every metric while Asian, and most of the time European, populations consistently recorded the lowest prevalence. 

- **Daily Smoking and Vaping:** **Daily smoking prevalence recorded relatively low spread however Māori smoking rate was recorded at 2.63x European/Other 3.33x Asian.** Pacific peoples were 2nd at 5 percentage points lower. Daily vaping had relatively high spread with high stratification across the ethnicities. **These prevalences showed that over 1 in 4 Māori adults and exactly 1 in 5 pacific adults vape daily.**

- **Self-rated health and Psychological distress:** Self-rated health being poor had the lowest variance and prevalence across all indicators by far potentially showing how no matter the prevalence of these other indicators of health people still won't admit when their health is struggling (however this is a weak link). **Māori (2.28x) and Pacific (1.83x) were however roughly double the rate of European/Other.** Psychological distress being high or very high were a different story with relatively high prevalence in all ethnicities compared to other indicators with the exception of Māori who are actually below Pacific peoples in this metric while still very close. **Nearly 1 in 4 Pacific and Maori adults report high or very high psychological distress.**

- **Hazardous Drinking and Cannabis use:** For these last two indicators focussing on addiction it is the trend that Asian adults are significantly lower and Māori adults significantly higher than European/Other and Pacific adults (who relatively in the middle. Interestingly, for both of these addiction indicators European/Other adults show higher prevalences (although not by much) than Pacific adults. **For Hazardous drinking this showed very high divergence between Asian (4.4%) and Māori (27.0%) at 6.14x higher, while European/Other and Pacific cluster closely together (18.8% vs. 17.5%). The use of Cannabis by Māori in the past year was 29.3% which was 1.85x European/Other and 7.33x Asian.**

