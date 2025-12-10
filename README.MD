# Youth Nutrition, Physical Activity, & Obesity - Youth Risk Behavior Surveillance System (2001-2023)
## Table of Contents
- [Project Background & Overview](#project-background--overview)
- [Data Model](#data-model)
- [Executive Summary](#executive-summary)
- [Insights](#insights)
    - [By Sex](#by-sex)
    - [By Race/Ethnicity](#by-raceethnicity)
    - [By Grade](#by-grade)
- [Recommendations](#recommendations)
- [Notes & Other Caveats](#notes--other-caveats)
- [Tools & Resources Used](#tools--resources-used)

## Project Background & Overview
The Youth Risk Behavior Surveillance System (YRBSS) collects health related data from U.S. high school students. This dashboard is designed to help public health departments and policymakers have a better understanding of youth health behaviors in order to enhance decisions with resource allocation and policy development. 

Percentages of stratisfied samples were gathered across specific health questions to ensure proper representation across key demographics. The following categories and their corresponding measurements consist of the following:
1) **Obesity/Weight Status**
- Percent of students in grades 9-12 who have obesity
- Percent of students in grades 9-12 who have an overweight classification
2) **Fruit/Vegetable Consumption**
- Percent of students in grades 9-12 who consume fruit less than 1 time daily
- Percent of students in grades 9-12 who consume vegetables less than 1 time daily
3) **Physical Activity/Education Engagement** 
- Percent of students in grades 9-12 who achieve 1 hour or more of moderate-and/or vigorous-intensity physical activity daily
- Percent of students in grades 9-12 who participate in daily physical education

This dashboard uses these categories to provide insights on two key dimensions. These dimensions being:
- **Trends Over Time:** Examine the change over time of Obesity/Weight Status, Fruit/Vegetable Consumption, and Physical Activity/Education Engagement by different demographics such as sex, race/ethnicity, and grade. 
- **Correlation Between Behaviors:** Explore how Obesity/Weight Status relates to Fruit/Vegetable Consumption and Physical Activity/Education Engagement.

## Data Model 
The YRBSS Nutrition, Physical Activity, & Obesity dataset was transformed to follow a star schema with **5 tables** and a total of **31,497 records** after incomplete records were excluded. The data was cleaned and modeled before any type of analysis took place. Details on the excluded records and other notes can be found [here](#notes--other-caveats).

The 5 tables consist of: 
- **1 fact table** (YRBSS_Measures_Fact)
- **4 dimension tables** (Time_Period_Dim, Question_Dim, Location_Dim, and Stratification_Dim)

![Data_Model](/Images/Data%20Model.png)

## Executive Summary
![Overview](/Images/Overview.png)
On average, **14%** of U.S. 9th-12th grade students are classified as being **obese/overweight**. Meanwhile, **42%** of students don't consume any type of **fruit/vegetable** once a day, and only **25%** engage in at least one hour of moderate **physical activity/education** per day. 

From **2001** to **2023**, the average percentage of students that classified as being **obese/overweight** has increased from **12%** to **16%** resulting in an overall increase of **4%**. Although there wasn't a significant change, there's still a correlation between **obese/overweight** students and **fruit/vegetable consumption**. Notably, the rate of lack of proper nutrition **increased** by almost **10%** from **2001 to 2023**, resulting in a **positive correlation** between both categories.

A similar pattern can be seen with physical activity. As the average percentage of students who are involved in **physical activity/education** an hour a day declined from **28%** in **2001** to **24%** in **2023**, the percentage of **obese/overweight students increased**, creating a **negative correlation** between the two categories.

Although there has been a **rise of obese/overweight** students due to the **increase in unhealthy behaviors**, this trend seems to be leading to a healthier direction heading into 2023. The percentage of **obese/overweight** students shows a **slight decline**, which aligns with the **decreasing rates** of **lack of fruit/vegetable consumption** and **increase of physical activity/education**. This trend can consistently be seen across all stratification groups.

A more detailed analysis can be found in the following section as it dives deeper into these correlations and trends for different stratification categories. The full interactive dashboard can be found [here](/YRBSS%20Nutrition,%20Physical%20Activity,%20&%20Obesity%20Dashboard.xlsm).

## Insights
### By Sex
![Sex Insights](/Images/Sex%20Insights.png)
When analyzing the data by sex, the average percentages remain similar as the total population with:
- **14%** of students classifying as **obese/overweight**.
- **42%** of students not consuming **fruits/vegetables at least once a day**.
- **25%** of students participating in at least one hour of **physical activity/education** a day.

**Trend of Obesity/Weight Status** 
- **Male** students have a **higher average percentage** of **obese/overweight** students when compared to **female** students across all years. 
- In **2001, 14%** of **male** students were obese/overweight while the **female** percentage was only **9%**. The gap between the two decreased as the years progressed with **17%** of **male** and **15%** of **female** students classifying as obese/overweight in **2023**. 
- The percentages of **obese/overweight** students for **both sexes** were on a **rise** from **2001 to 2023**.

**Trend of Fruit/Vegetable Consumption**
- The percentages for both sexes were almost identical throughout most years with **2021** being the year that saw the biggest difference where **51%** of **male** and **47%** of **female** students lacked fruit/vegetable intake. This gap slowly decreased again in **2023** as the percentage for **male** students was **49%** and **46%** for **female** students.
- **Both sexes** saw an overall increase of lack of proper nutrition from **2001 to 2023**, with both sexes starting around **37%** in **2001**. In **2023**, **male** percentages increased to **49%** and **female** perentages to **46%**.
- **Correlation with Obesity/Weight Status:** As the overall average percentage of **lack of fruit/vegetable intake increases**, the percentage of **obese/overweight students also increases**. This demostrates the **positive correlation** between the two categories. 

**Trend of Physical Activity/Education Engagement**
- Male students were physically more active compared to female students across all years. The biggest gap between the two sexes was in **2011** with **32%** of **male** students and **20%** of **female** students engaging in physical activity/education. By **2023**, the gap was proportionally the same with the percentages being **30%** for **males** and **18%** for **females**.
- Both sexes experienced a decline of physical activity/education over the years with **female** students showing a more defined drop from **25%** in **2001** to **18%** in **2023**. 
- **Correlation with Obesity/Weight Status:** As the overall average levels of **physical activity/education declined** throughout the years, the percentage of **obese/overweight students** continued to grow which showcases a **negative correlation** between the two categories.  

### By Race/Ethnicity
![Race/Ethnicitys](/Images/Race%20Ethnicity%20Insights.png)
When analyzing the data by race/ethnicity, the average percentages remain similar as the total population with:
- **15%** of students classifying as **obese/overweight**.
- **43%** of students lacking daily **fruit/vegetable consumption**.
- **24%** of students participating in an hour of **physical activity/education** per day.

**Trend of Obesity/Weight Status** 
- The average percentage of students who are **obese/overweight increased** from **2001 to 2023** for **every** race/ethnicity.
- **Non-Hispanic White** and **Asian** students consistently had the **lowest** amount of **obese/overweight** students across all years with **Asian** students being the **lowest** overall. 
- **Hawaiian/Pacific Islanders** had the **highest** percentage of **obese/overweight**  students from **2017 to 2023**, peaking in **2021** with **22%**. **American Indian/Alaska Native, Hispanic, and Non-Hispanic Black** students were not far behind with **21%, 20%, and 19%** respectively.

**Trend of Fruit/Vegetable Consumption**
- Majority of groups experienced an **increase** in lack of proper nutrition from **2001 to 2023**. 
- The **Hawaiian/Pacific Islander** group was the only one that did not show a consistent increase over time. This group experienced dramatic changes, dropping to its lowest point of **34%** in **2013**, rising significantly to **46%** in **2015**, and then declining again to one of the lower levels in **2023** with **41%**.
- **Non-Hispanic Black** students had the **highest percentages** across all years, while **Asian** students consistently had the **lowest**.  
- **Correlation with Obesity/Weight Status:** Both categories have a **positive correlation** with each other as the overall average percentage of **obese/overweight** students **rises** when the **lack of fruit/vegetables intake** also **increases**.

**Trend of Physical Activity/Education Engagement**
- Most of the groups experienced a **decline** in engagement in moderate **physical activity/education** from **2001 to 2023**.
- **Hawaiian/Pacific Islander** students had a different pattern, with the percentage being the **lowest** in **2005**, increasing to **31% in 2013**, and decreasing to one of the **lowest** for the rest of the years, **excluding 2023**.
- **Asian** students had one of the **lowest** percentages among all groups, either tied or beaten by **Hawaaiian/Pacific Islander** students from **2007-2009** and **2017-2021**.
- **Correlation with Obesity/Weight Status:** Across the years, as the overall average percentage of moderate **physical activity/education increases**, the **obese/overweight levels decline**, resulting in a **negative correlation** between the two categories.  

### By Grade 
![Grade Insights](/Images/Grade%20Insights.png)
When analyzing the data by grade level, the average percentages remain similar as the total population with:
- **14%** of students being **obese/overweight**.
- **42%** of students lacking daily **fruit/vegetable consumption**.
- **24%** of students participating in an hour or more of **physical activity/education** daily.

**Trend of Obesity/Weight Status**
- The **obese/overweight** percentages among all grades were very similar with one another, with the average percentage of **all grades** starting around **12%** in **2001** and increasing to **16%** in **2023**.

**Trend of Fruit/Vegetable Consumption**
- Similar to the obese/overweight trends, the percentage of students that lacked **fruit/vegetable intake increased** among **all grades** from **2001 to 2023**, increasing from an average of **37%** to around **47%**.
- **Correlation with Obesity/Weight Status:** Both categories had a **positive correlation** with each other as the overall average percentages for both, **obese/overweight students** and **lack of proper nutrition, increased** across all years. 

**Trend of Physical Activity/Education Engagement**
- **9th and 10th graders** had the **highest** average percentages of **physical activity/education engagement** with **9th graders** leading across all years. In **2001, 40% of 9th grade** students and **30% percent of 10th grade** students were involved in said activities which ended up **decreasing** to **29% for 9th graders** and **24% for 10th graders** in **2023**.
- **11th and 12th grade** levels followed a **different trend** compared to **9th and 10th grade**. In **2001**, **11th grade** saw **21%** of its students engaged in physical activity and **12th grade** saw **18%**. In **2023**, **both grades** reported **21%**, showing that the percentage increased for **12th grade** while the percentage for **11th grade** remained the same.
 
- **Correlation with Obesity/Weight Status:** Although the trends differed between the younger grades from the older ones, the overall correlation remained the same as the other stratifications. Both categories had a **negative correlation** as **obese/overweight** levels **increased** when **physical activity/education** decreased. Even though **11th and 12th grade** had an **increase** in **physical activity/education**, the overall correlation was still **negative** due to the **decreasing**, but more dramatic, trend of **9th and 10th grade** students.

## Recommendations
The average percentages of obese/overweight students have increased from **11% (2001) to 16% (2023)**. To decrease these rates, below are a few recommendations **public health departments** and **policymakers** can incorporate.

### Nutrition
Since **42%** of students do not consume fruits/vegetables on a daily basis and this percentage has incresed from **37% (2001)** to **47% (2023)**, public health departments and policy makers can:

1. **Encourage schools to create more nutrition related programs and make them required courses rather than electives.**
    - *Example: Cooking, gardening, or food courses that teach the science and importance of proper nutrtion.*

    **Expected Impact**: Requiring students to take nutritional programs, will increase their understanding of the importance of proper nutrition. Also, incorporating hands on experiences can also increase interest, leading to an increase of proper nutrition intake. 

2. **Increase funding to improve quality and appeal of cafeteria foods.**

   **Expected Impact**: By providing schools with better funding for cafeteria foods, schools will be able to provide better tasting meals that include fruits/vegetables resulting in an increase of fruit/vegetable consumption.

3. **Encourage schools to survey their students about their favorite meals that include fruits/vegetables and incorporate them into the lunch menu.**

    **Expected Impact**: There will be an increase in fruit/vegetable consumption within schools if cafeterias serve what students enjoy. A survey that gathers information about student's favorite meals, can have a positive effect on the appeal towards fruits and vegetables. 

### Physical Activity
Since **25%** of students are not involved in daily physical activity/education and this percentage has declined from **28% (2001)** to **24% (2023)**, public health departments and policy makers can: 
1.  **Encourage schools to incorporate physical movement in classrooms and learning activities.**
    - *Example: Create stations around the classroom or hallways where students have to move from one location to the other to complete tasks*. 

    **Expected Impact**: Including movement throughout the school day can increase the student's overall physical activity as well as create a more engaging learning environmnent.

2. **Create policies requiring high schools to introduce recess for their students.** 

    **Expected Impact**: Introducing recess can provide students with an additional opportunity to be physically active during school. Essentially acting as secondary PE class in order to increase physical activity for students. 

3. **Provide schools with more funding so they are able to purchase devices like step counters and goal driven prizes.** 

    **Expected Impact**: Gamifying physical activity, especially with prizes, can create a healthier and motivating environment for students which will result in an increase of physical activity. 

## Notes & Other Caveats
- Any rows that didn't include data values were removed as they brought no meaningful insights. The Hawaiian/Pacific Islander had no data values for 2003, which affected the flow of the line chart for this group. Because the values of 2001 could not connect to another point, the values for this year weren't displayed. The actual values of 2001 for this group were:
  - 9.8% for the obesity/overweight line chart
  - 41.8% for the lack of fruit/vegetables line chart
  - 35.1% for the physical activity/education line chart
- Certain records that had a location_description of "Tennessee" and location_abbr of "TN" but had the lat/lon coordinates of location_description of "South Dakota" in the location_Dim table, were set to null as it was uncertain if the record took place in Tennessee or South Dakota. 
- The Sugary Drinks category was excluded from the analysis as this category did not have data values for the years 2001, 2003, and 2005 of the study.
## Tools & Resources Used
- **Data Preprocessing & Cleaning:** Excel (Power Query)
- **Data Normalization:** Excel (Power Query, Power Pivot, DAX)
- **Data Visiualization:** Excel Charts
- **Original Dataset:** *Nutrition, Physical Activity, and Obesity - Youth Risk Behavior Surveillance System*, dataset can be found [here](https://catalog.data.gov/dataset/nutrition-physical-activity-and-obesity-youth-risk-behavior-surveillance-system).
  - License Notice: This project includes data derived from the original dataset, which is licensed under the Open Database License (ODbL). Modified data included in the project is shared under the same license.