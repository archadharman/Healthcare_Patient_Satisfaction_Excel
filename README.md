# Healthcare Patient Satisfaction Analysis & Excel Dashboard

An end-to-end Excel data analysis and dashboarding project evaluating **2,200 patient visits** across **five hospital branches** (**Abu Dhabi, Ajman, Al Ain, Dubai, and Sharjah**) and **eight clinical departments** over a full calendar year. The workbook models relational lookup tables (`Patient_Visits`, `Departments`, `Branches`, and `VisitType`) alongside interactive slicers and visual KPIs to track patient satisfaction (PSAT), wait times, consultation times, and service-level performance.

![Healthcare Patient Satisfaction Dashboard](dashboard/healthcare-patient-satisfaction-dashboard.png)

## Key KPIs & Summary Metrics

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Visits** | **2,200** | Across 5 branches, 8 departments, and 3 visit types |
| **Avg. Waiting Time** | **62.34 mins** | Mean wait time across recorded visits (5–120 min range) |
| **Avg. Consultation Time** | **27.48 mins** | Mean doctor consultation duration (10–45 min range) |
| **Avg. Staff Behavior Rating** | **2.96 / 5.00** | Evaluated across non-null patient responses |
| **Avg. Facility Cleanliness Rating** | **2.96 / 5.00** | Evaluated across non-null patient responses |
| **Avg. Overall Satisfaction (PSAT)** | **2.72** | Overall satisfaction score across all 2,200 visits |

## Dataset Structure

The source Excel workbook (`healthcare_patient_satisfaction.xlsx`) is organized into four sheets:

- **`Patient_Visits` (2,200 rows × 14 columns):** Transaction-level visit records including `Visit_ID`, `Patient_ID`, `Branch_ID`, `Department_ID`, `VisitType_ID`, `Visit_Date`, `Appointment_Time_Slot`, `Patient_Age_Group`, `Insurance_Type`, `Waiting_Time_Minutes`, `Doctor_Consultation_Time_Minutes`, `Staff_Behavior_Rating`, `Facility_Cleanliness_Rating`, and `Overall_Satisfaction_Rating`.
- **`Departments` (8 records):** `D01` General Medicine, `D02` Cardiology, `D03` Orthopedics, `D04` Dermatology, `D05` Pediatrics, `D06` Neurology, `D07` ENT, and `D08` Gynecology.
- **`Branches` (5 records):** `B01` Dubai, `B02` Abu Dhabi, `B03` Sharjah, `B04` Ajman, and `B05` Al Ain.
- **`VisitType` (3 records):** `V01` Walk-in, `V02` Appointment, and `V03` Emergency.

## Dashboard Highlights & Analytical Insights

- **Interactive Filtering:** Slicers for **Department**, **Visit Type**, and **Hospital Branch** enable dynamic cross-filtering across KPI cards and charts.
- **Visit Type & Time Slot Performance:** Comparison of patient satisfaction by visit channel (**Appointment**, **Emergency**, **Walk-in**) and time-of-day slot (**Morning**, **Afternoon**, **Evening**), highlighting how peak wait periods affect overall ratings.
- **Monthly Satisfaction Trend:** Month-by-month tracking across January–December to spot seasonal fluctuations and service dips.
- **Departmental Wait vs. Consultation Analysis:** Side-by-side comparison of average waiting time and doctor consultation time across all eight clinical specialties to pinpoint bottlenecks.
- **Branch-Level Experience:** Multi-metric comparison across branches covering overall satisfaction, facility cleanliness, and staff behavior.
- **Insurance & Age Group Breakdown:** Segmentation across **Government Insurance**, **Private Insurance**, and **Self-Pay** by **Adult**, **Child**, and **Senior** patient groups.
- **Data Quality & Missingness Note:** The raw `Patient_Visits` table contains missing values in select operational/rating fields (`Waiting_Time_Minutes`, `Doctor_Consultation_Time_Minutes`, `Staff_Behavior_Rating`, and `Facility_Cleanliness_Rating`) and out-of-band values in `Overall_Satisfaction_Rating` (`0` and `6` alongside `1–5`), making data validation and cleaning an important part of reproducible reporting.

## Tools & Skills Demonstrated

- **Microsoft Excel:** PivotTables, slicers, summary KPI cards, data validation, and dashboard layout design
- **Data Analysis & QA:** Multi-table relational mapping, missing-value auditing, segmentation analysis, and operational bottleneck identification

