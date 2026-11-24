# BrightTV-Case-Study
# 📺 Bright TV | Viewership & User Analytics Case Study

> **Transforming raw television viewership data into meaningful business insights through data analytics, SQL, and interactive visualisation.**

---

## 📌 1. Project Overview

The Bright TV case study focuses on analysing television viewership and user profile data to understand audience behaviour, content performance, and engagement trends.

The project involves working with two datasets containing viewership activity and user profile information. Using SQL and Databricks, the data is explored, cleaned, transformed, and prepared for further analysis and visualisation.

The purpose is to identify meaningful patterns in audience engagement and provide data-driven recommendations that can assist Bright TV in making informed decisions about content performance, scheduling, and audience growth.

The project follows the complete data analytics process, from understanding business requirements and preparing raw datasets to developing dashboards and presenting actionable findings.

---

## 🎯 2. Business Objectives

The primary objective is to understand how audiences interact with Bright TV's content and identify opportunities to improve viewer engagement.

### Key Business Questions

The analysis aims to answer the following questions:

**Content Performance**
- Which content attracts the highest number of viewers?
- What are the top three most-watched content titles?
- Which genres perform best in terms of viewership?
- What is the average watch time percentage across different content?

**Audience Behaviour**
- Who are Bright TV's viewers?
- Which age groups contribute the most to viewership?
- How do viewing habits differ across audience segments?
- What are the differences between weekday and weekend viewing behaviour?

**Engagement & Growth**
- What are the peak viewing hours?
- How does viewing activity change throughout the day?
- What is the monthly active user (MAU) trend?
- What is the month-on-month growth in active users?
- Which periods experience the highest audience engagement?

---

## 🗂️ 3. Dataset Overview

The analysis uses two primary datasets stored in the Bright TV database.

| Dataset | Description |
|---|---|
| `brighttv_viewrship` | Contains viewer activity and content viewership information |
| `bright_tv_userprofiles` | Contains user profile information used for audience segmentation |

### Dataset Relationship

The two datasets are combined to connect viewing activity with information about the users responsible for that activity.

This enables analysis beyond total viewership by allowing audience behaviour to be explored across different user characteristics.

**Data relationship:**

`User Profiles` → `User ID` ← `Viewership Records`

The user identifier serves as the linking field, subject to verification of the actual column names and uniqueness of the profile records.

---

## 🔄 4. Eight-Step Data Analytics Workflow

The project follows eight structured stages.

### Step 1: Business Understanding & Project Planning

The first stage involved understanding Bright TV's business requirements and identifying the questions that the analysis needed to answer.

The business requirements were translated into measurable analytical objectives, including content performance, viewer demographics, engagement patterns, and monthly audience growth.

**Activities:**
- Identified the main business problem.
- Defined the objectives of the analysis.
- Developed business questions and analytical requirements.
- Identified the datasets required.
- Organised the project workflow and tasks using Miro.
- Established the metrics needed to measure audience engagement.

**Deliverable:** A structured analytical plan aligned with Bright TV's business objectives.

### Step 2: Data Exploration & Initial Inspection

The next stage involved loading and exploring the available datasets in Databricks.

The objective was to understand the structure, quality, and contents of each dataset before performing any transformations.

**Activities:**
- Loaded the viewership and user profile datasets.
- Examined table structures and column names.
- Reviewed data types and field descriptions.
- Inspected sample records.
- Identified potential missing values and duplicate records.
- Examined timestamp formats and user identifiers.
- Assessed whether the datasets contained the necessary fields to answer the business questions.

**Deliverable:** An understanding of the available data, its structure, and potential quality issues.

### Step 3: Data Cleaning & Quality Checks

Data cleaning was performed to improve data consistency and reliability before analysis.

The cleaning process focused on identifying records that could affect the accuracy of the analytical results.

**Cleaning rules and checks:**

| Area | Cleaning approach |
|---|---|
| Missing values | Identify NULL and blank values and assess whether they affect the analysis |
| Duplicate records | Check for duplicate records using appropriate record identifiers |
| Data types | Ensure dates, timestamps, numerical values, and identifiers use suitable data types |
| User identifiers | Standardise identifier formats and check for invalid or missing IDs |
| Text fields | Remove unnecessary whitespace and standardise text formatting where appropriate |
| Numerical values | Check for invalid or unexpected values, such as negative viewing durations |
| Timestamps | Validate timestamp formats and identify records with invalid dates |
| Data consistency | Check that related fields contain logically consistent values |

Records were assessed according to their relevance to the analysis rather than automatically removing every record containing a missing value.

**Deliverable:** Cleaner and more consistent datasets suitable for transformation and analysis.

### Step 4: Timestamp Transformation – UTC to SAST

An important part of the analysis involved converting timestamps from Coordinated Universal Time (UTC) to South African Standard Time (SAST).

This conversion is necessary because Bright TV's audience activity needs to be interpreted using the correct local time when analysing peak viewing periods and daily viewing behaviour.

South Africa operates on SAST (UTC+2) throughout the year and does not observe daylight saving time.

**Transformation process:**

1. Identified the timestamp fields stored in UTC.
2. Converted the timestamps to the `Africa/Johannesburg` timezone.
3. Created local date and time fields for analysis.
4. Extracted the hour and day of the week.
5. Used the converted timestamps to identify peak viewing periods and compare weekday and weekend activity.

**Example SQL transformation using Databricks:**

```sql
SELECT
    *,
    from_utc_timestamp(
        viewing_timestamp,
        'Africa/Johannesburg'
    ) AS viewing_timestamp_sast
FROM brighttv_viewrship;
```

Additional date and time fields can then be extracted:

```sql
SELECT
    viewing_timestamp_sast,

    DATE(viewing_timestamp_sast) AS viewing_date,

    HOUR(viewing_timestamp_sast) AS viewing_hour,

    DAYOFWEEK(viewing_timestamp_sast) AS day_of_week

FROM cleaned_viewership;
```

*Note: `viewing_timestamp` represents the timestamp column placeholder and should be replaced with the actual column name in the dataset.*

**Why this matters:**

Without timezone conversion, viewing activity may be assigned to the wrong local hour or calendar day. This could produce misleading results when identifying peak viewing hours and comparing weekday and weekend behaviour.

**Deliverable:** A timestamp-adjusted dataset suitable for local viewing-time analysis.

### Step 5: Data Integration – Joining User Profiles & Viewership

After cleaning and transforming the datasets, the next stage involved combining user profile information with viewership records.

The purpose of this step was to connect individual viewing activities with the corresponding user information.

**Datasets involved:**

- `brighttv_viewrship` – Viewership activity.
- `bright_tv_userprofiles` – User profile information.

**Join approach:**

The datasets are linked using their shared user identifier.

An appropriate SQL join allows viewing records to be analysed alongside user profile attributes.

Example:

```sql
SELECT
    v.*,
    u.*
FROM cleaned_viewership v
LEFT JOIN cleaned_userprofiles u
    ON v.user_id = u.user_id;
```

A LEFT JOIN retains the viewership records even when a matching user profile is unavailable. Unmatched records can then be investigated.

**Integration checks:**
- Verified that the joining fields use compatible data types.
- Checked for duplicate user identifiers in the profile table.
- Investigated unmatched user records.
- Checked whether the join increased the number of records unexpectedly.
- Ensured that joining the datasets did not unintentionally multiply viewership records.

**Why this matters:**

Combining the datasets makes it possible to analyse viewing behaviour across different audience groups rather than treating all viewers as one group.

It also supports demographic analysis, including age-group comparisons and audience segmentation.

**Deliverable:** An integrated dataset containing viewership activity and corresponding user profile information.

### Step 6: SQL Analysis & Business Metrics

Once the data was cleaned, transformed, and integrated, SQL was used to investigate the business questions and calculate relevant performance metrics.

The analysis focused on identifying trends, comparing audience behaviour, and measuring content performance.

**Key analytical areas:**

| Analysis | Business Metric |
|---|---|
| Content performance | Top three most-watched content titles |
| Viewer engagement | Average watch time percentage |
| Genre performance | Viewership by genre |
| Audience segmentation | Viewership by age group |
| Monthly growth | Month-on-month audience growth |
| Audience activity | Monthly Active Users (MAU) |
| Peak periods | Viewership by hour |
| Viewing behaviour | Weekday vs weekend comparison |

**Examples of analytical techniques:**

- Aggregation functions such as `COUNT()`, `SUM()`, and `AVG()`.
- Grouping records using `GROUP BY`.
- Filtering relevant records using `WHERE`.
- Sorting results using `ORDER BY`.
- Common Table Expressions (CTEs) to organise complex queries.
- Date and timestamp functions for time-based analysis.
- Conditional logic for categorising viewing activity.

The results were used to identify patterns and generate insights that could support Bright TV's business decisions.

**Deliverable:** SQL query results and calculated business metrics.

### Step 7: Data Visualisation & Dashboard Development

The analysis results were transformed into visual representations to make the findings easier to understand and interpret.

Different tools were used throughout the project to develop dashboards, communicate findings, and present the analysis.

**Dashboard and visualisation focus:**

- Top-performing content.
- Viewership distribution by genre.
- Average watch time percentage.
- Audience demographics and age groups.
- Monthly active users and growth trends.
- Peak viewing hours.
- Weekday versus weekend comparisons.

**Tools used:**

| Tool | Application |
|---|---|
| Power BI | Interactive business intelligence dashboards |
| Google Data Studio (Looker Studio) | Data visualisation and reporting |
| Microsoft Excel | Data analysis, summaries, and supporting visualisations |
| Lovable | Development of an interactive analytics dashboard |
| Canva | Visual design and presentation materials |
| Microsoft PowerPoint | Presentation of analytical findings |

The dashboards were designed to communicate key performance indicators and make audience trends easier to identify.

**Deliverable:** Interactive dashboards and visual reports presenting the analytical findings.

### Step 8: Insights, Recommendations & Final Presentation

The final stage involved interpreting the analytical results and translating them into meaningful business recommendations.

Rather than focusing only on numerical results, the objective was to explain what the findings mean for Bright TV.

**Areas of interpretation:**

- Identifying the content attracting the highest viewership.
- Understanding differences in audience engagement across age groups.
- Identifying peak viewing periods.
- Comparing weekday and weekend viewing patterns.
- Evaluating monthly active user trends.
- Identifying opportunities to improve content scheduling and audience engagement.

**Potential business recommendations:**

1. **Optimise content scheduling:** Use peak viewing periods to guide the scheduling of high-priority content.

2. **Understand audience preferences:** Use genre and demographic analysis to identify content that appeals to different audience segments.

3. **Monitor audience growth:** Track monthly active users and growth trends to evaluate changes in the active audience.

4. **Improve viewer engagement:** Use watch-time metrics to understand how effectively content retains viewer attention.

5. **Make data-driven programming decisions:** Use historical viewership trends to support future content planning.

**Deliverable:** A final presentation communicating the key findings, insights, and recommendations.

---

## 📊 5. Key Performance Indicators (KPIs)

The following metrics form the foundation of the Bright TV analysis.

| KPI | Description |
|---|---|
| Total Viewership | Total number of viewing records or views, according to the selected counting method |
| Top 3 Content | Three content titles with the highest viewership |
| Average Watch Time % | Average percentage of content watched |
| Genre Performance | Viewership distribution across content genres |
| Monthly Active Users | Distinct users with qualifying viewing activity during a month |
| Monthly Growth % | Percentage change in monthly active users compared with the previous month |
| Peak Viewing Hours | Hours with the highest recorded viewing activity |
| Weekday vs Weekend | Comparison of audience activity across weekdays and weekends |

---

## 🛠️ 6. Tools & Technologies

The project incorporated several tools across planning, data preparation, analysis, visualisation, and presentation.

| Tool | Purpose |
|---|---|
| Miro | Project planning, workflow mapping, and organisation |
| Databricks | Data exploration, SQL querying, cleaning, and transformation |
| Microsoft Excel | Data analysis, data organisation, and supporting calculations |
| Power BI | Interactive dashboards and business intelligence |
| Google Data Studio (Looker Studio) | Data visualisation and reporting |
| Canva | Visual design and project materials |
| Microsoft PowerPoint | Final presentation and data storytelling |
| Lovable | Interactive dashboard development |

---

## 💻 7. Interactive Dashboard

An interactive dashboard was developed using Lovable to provide a visual representation of the Bright TV analysis.

**Explore the dashboard:**

🔗 **Lovable Dashboard:** https://watch-wise-scope.lovable.app/

---

## 📁 8. Project Deliverables

The completed case study includes:

- Business requirements and analytical questions.
- Data exploration and quality checks.
- Data cleaning and preparation.
- UTC-to-SAST timestamp transformation.
- User profile and viewership data integration.
- SQL analysis and business metrics.
- Data visualisations and interactive dashboards.
- Business insights and recommendations.
- Final project presentation.

---

## 🧠 9. Skills Demonstrated

**Technical Skills**

`SQL` · `Databricks` · `Data Cleaning` · `Data Transformation` · `Data Integration` · `Data Analysis` · `Excel` · `Power BI` · `Looker Studio`

**Analytical Skills**

`Business Understanding` · `Exploratory Data Analysis` · `Audience Segmentation` · `Trend Analysis` · `KPI Development` · `Insight Generation` · `Data Storytelling`

**Professional Skills**

`Problem Solving` · `Critical Thinking` · `Project Planning` · `Communication` · `Business Recommendations`

---

## 🏁 10. Project Conclusion

The Bright TV case study demonstrates the application of data analytics techniques to explore television viewership, understand audience behaviour, and identify content engagement trends.

Through data exploration, cleaning, transformation, integration, SQL analysis, and visualisation, the project illustrates how raw datasets can be converted into meaningful information that supports business decision-making.

The project also highlights the importance of combining technical data skills with business understanding to communicate findings and develop practical recommendations.

---

### 👩🏽‍💻 Author

**Boitumelo Tsotetsi**

*Data Analytics Portfolio Project | Bright TV Viewership & User Analytics*



