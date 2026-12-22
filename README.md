# MediCare Plus Healthcare Performance Analysis

### Billing, appointments and operational performance in a simulated hospital

This project uses SQL Server, Excel and Power BI to investigate two operational questions. Which invoices need reconciliation? Where should staff investigate missed visits?

## Project Overview

The [Excel dashboard](Images/Business_dashboard.png) shows **11,318 appointments** and approximately **$12.3M billed** across the 2023–2025 reporting period. The original analysis flagged **$4.19M in invoice face value** for review. Partially paid bills are included, so the unpaid balance cannot be calculated from these records alone.

## Business Objectives

- Group invoices by payment status and identify records requiring follow-up.
- Compare completion, cancellation and no-show rates using consistent denominators.
- Examine department and physician activity alongside appointment volumes.
- Identify what additional evidence would be needed to estimate financial impact.

## About the Data

### Dataset Summary

The project uses synthetic data. These figures describe the report snapshot. The sample generator below produces a different population.

| Category | Reported value |
|---|---:|
| Patients | 6,000 |
| Doctors | 50 |
| Departments | 15 |
| Appointments | 11,318 |
| Analysis period | 2023–2025 |
| Invoice face value, rounded | $12.3M |

### Database Structure
### OLTP diagram

![OLTP Diagram](Images/OLTP_Database_Schema.png)

#### Reference Tables
- AppointmentStatus
- PaymentStatus
- PaymentMethod
- Diagnosis
- Department

#### Core Entity Tables
- Patient
- Doctor
- Treatment

#### Transactional Tables
- Appointment
- MedicalRecord
- Prescription
- AppointmentTreatment
- Billing

### Data Warehouse Design
### Data Warehouse Diagram

![Data Warehouse Diagram](Images/Data_Warehouse_Star_Schema.png)

The OLTP system was transformed into a **Star Schema Data Warehouse** comprising:

#### Fact Tables
- FactAppointments
- FactBilling
- FactTreatments

#### Dimension Tables
- DimPatient
- DimDoctor
- DimDepartment
- DimDate
- DimDiagnosis
- DimTreatment
- DimPaymentStatus
- DimPaymentMethod
- DimAppointmentStatus

This structure enabled efficient multidimensional analysis in **Power BI** and **Excel**.

---

## Methodology

### Phase 1: OLTP Database Design
Designed and implemented a normalized healthcare database in **Microsoft SQL Server** using **Third Normal Form (3NF)** to ensure relational integrity.

### Phase 2: Data Population
[Sample Data.sql](SqlScripts/Sample%20Data.sql) generates 6,000 patients and loops over 10,000 appointments. On a fresh database with the supplied status IDs, its rules assign 6,000 completed, 1,500 scheduled, 1,300 cancelled, 800 no-show and 400 rescheduled appointments. These are expected counts from the code, assuming all inserts succeed.

The dashboard shows 1,318 more appointments. The source of this difference is unresolved. Reproducing the report requires the original export or a documented transformation bridging the two populations. The generator cycles through 50 doctors and assigns statuses by row number, which can create artificial differences between doctors.

### Phase 3: Data Warehouse Design & ETL
Built a **Star Schema Data Warehouse** using **T-SQL** and **Power Query**.

Transformation activities included:
- Data cleaning
- Standardization
- Derived attributes
- Validation checks
- Referential integrity enforcement

### Phase 4: SQL Analysis
Developed advanced SQL queries using:

- JOINS
- CTEs
- Window Functions
- Aggregations
- Ranking Functions
- Running Totals

to uncover operational and financial insights.

### Phase 5: Excel Reporting Model
Developed a structured **Excel Performance Dashboard** using:

- Power Pivot
- PivotTables
- PivotCharts
- KPI Cards
- Slicers
- Executive Reporting Layout

### Phase 6: Power BI Dashboard Development
Developed an interactive **3-page Power BI Dashboard** featuring:

- Executive Overview
- Doctor Performance Analysis
- Doctor Detail Drill-through

### Phase 7: Business Intelligence Interpretation
Translated findings into strategic business recommendations for:

- Revenue optimization
- Operational improvement
- Physician performance management
- Service diversification

---

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| Microsoft SQL Server (T-SQL) | Database Design, ETL, Query Optimization |
| Power BI | Interactive Dashboard Development |
| DAX | KPI Measures & Calculations |
| Power Query | Data Cleaning & Transformation |
| Microsoft Excel / Power Pivot | Executive Reporting |
| SQL Server Security | Role-Based Access Control |
| Star Schema Modelling | Data Warehouse Architecture |
| Business Intelligence | Strategic Decision-Making |

---

## Dashboard

The original previews retain their labels. Read revenue as billed value and treat collection figures as status-based indicators. [See the billing definitions](#billing-review).

This project includes both an **interactive Power BI dashboard** and an **Excel executive reporting dashboard** for management reporting and decision-making.

---

## Power BI Dashboard

The Power BI solution was developed across **three analytical pages**.

### 1. Executive Overview Dashboard
Tracks:

- Total Revenue
- Collection Rate
- Appointment Completion Rate
- Appointment Status Distribution
- Department Performance
- Revenue Trends
    
![Power BI overview](Images/Overview.png)

### 2. Doctor Performance Dashboard
Tracks:

- Doctor Revenue Ranking
- Completion Rates
- Monthly Appointment Trends
- Diagnosis Distribution
- Treatment Cost Analysis

  ![Doctor Performance](Images/Doctor_Performance.png)

### 3. Doctor Detail (Drill-through)
Provides:

- Individual Physician Profile
- Monthly Revenue Trends
- Clinical Ledger
- Patient Demographics
- Diagnosis Mix
  
![Doctor Details](Images/Doctor_Details_(Drill_Through).png)

---

## Excel Executive Dashboard

The Excel dashboard was developed for:

- Executive reporting
- Offline analysis
- Printable performance packs
- Board-level performance reviews

### Dashboard Features

#### KPI Cards
- Total Patients
- Total Appointments
- Total Revenue
- Collection Rate

#### Analytical Visuals
- Revenue by Department
- Monthly Revenue Trend
- Payment Status Distribution
- Patient Age Distribution
- Top Doctors by Revenue

#### Interactive Features
- Year Filters (2023–2025)
- Department Slicers
- Year-on-Year Comparison

### Excel Dashboard Preview

![Excel Dashboard](Images/Business_dashboard.png)

---

## Key Insights

### Billing review

The original analysis reported **2,630 bills** with a combined face value of **$4.19M**. The following breakdown comes from the original report and has not been independently reproduced from invoice rows.

| Status | Invoice face value | Next check |
|---|---:|---|
| Pending and Insurance Pending | $3.19M | Match receipts and insurer decisions to each bill |
| Partially Paid | $1.00M | Deduct verified payments and reconcile adjustments |
| Total flagged | $4.19M | Review each bill once |

The flagged invoices represent approximately **34% of billed value** using the rounded $12.3M denominator. The original 40.4% figure cannot be derived from these two totals.

The [billing schema](SqlScripts/OLTP%20Table.sql) stores invoice totals and payment statuses. It lacks payment allocations. The [monthly reporting view](SqlScripts/Views.sql) divides invoice value marked Completed by all billed value for its collection measure. Its complement also includes failed and refunded statuses. Neither measure establishes cash collected or the remaining balance.

Treat `OutstandingRevenue`, `AmountOutstanding`, `IsOutstanding` and `fn_GetOutstandingBalance` as status-based review indicators. The [procedure](SqlScripts/Stored%20Procedures.sql) and [function](SqlScripts/Function.sql) include the full value of partially paid invoices. A payment ledger linked by BillingID would allow a balance calculation after reconciling receipts, refunds and adjustments.

### Appointment outcomes

The original report gives **64.7% completed** across all 11,318 appointments. Its **13.8% cancellation** and **8.5% no-show** rates use resolved visits only. The exact underlying counts need verification against the original snapshot. Scheduled and rescheduled records cannot be counted as lost visits.

For a consistent comparison, use all appointment rows for the completion rate. For resolved visits, include only Completed, Cancelled and No-Show. The generator’s expected all-row completion rate is **60%** (6,000 of 10,000).

### Department and patient mix

The Excel dashboard ranks Radiology ($1.6M), Urology ($1.5M) and Ophthalmology ($1.4M) highest by billed value. Together they account for about 37% of the rounded total. The dashboard classifies 5,247 of 6,000 patients as paediatric (87.5%). These patterns describe the synthetic sample. They do not establish unmet demand or justify expanding a service.

## Validation queries

Run these read-only checks against the operational database before comparing a new run with the published snapshot. Keep appointment and billing counts separate to avoid multiplying visits through joins.

```sql
SELECT ps.StatusName, COUNT_BIG(*) AS Bills,
       SUM(b.TotalAmount) AS InvoiceFaceValue
FROM Billing AS b
JOIN PaymentStatus AS ps ON ps.PaymentStatusID = b.PaymentStatusID
GROUP BY ps.StatusName;

SELECT COUNT_BIG(*) AS BillsForReview,
       SUM(b.TotalAmount) AS FlaggedInvoiceValue,
       SUM(CASE WHEN ps.StatusName = 'Partially Paid'
                THEN b.TotalAmount ELSE 0 END) AS PartialInvoiceValue
FROM Billing AS b
JOIN PaymentStatus AS ps ON ps.PaymentStatusID = b.PaymentStatusID
WHERE ps.StatusName IN ('Pending', 'Insurance Pending', 'Partially Paid');

WITH counts AS (
    SELECT COUNT_BIG(*) AS Total,
           COUNT_BIG(CASE WHEN s.AppointmentStatusName = 'Completed' THEN 1 END) AS Completed,
           COUNT_BIG(CASE WHEN s.AppointmentStatusName = 'Cancelled' THEN 1 END) AS Cancelled,
           COUNT_BIG(CASE WHEN s.AppointmentStatusName = 'No-Show' THEN 1 END) AS Missed
    FROM Appointment AS a
    JOIN AppointmentStatus AS s ON s.AppointmentStatusID = a.AppointmentStatusID
)
SELECT Total, Completed, Cancelled, Missed,
       Completed + Cancelled + Missed AS Resolved,
       100.0 * Completed / NULLIF(Total, 0) AS CompletedPctAll,
       100.0 * Cancelled / NULLIF(Completed + Cancelled + Missed, 0) AS CancelledPctResolved,
       100.0 * Missed / NULLIF(Completed + Cancelled + Missed, 0) AS NoShowPctResolved
FROM counts;
```

## Recommendations

1. **Billing team** — Match each flagged invoice to payments before contacting patients. Track the count of unmatched bills and the verified amount still due separately.
2. **Scheduling team** — Pilot reminders in one department. Compare equal periods and report both visit counts and rates using the same status definitions.
3. **Management** — Review appointment volumes, capacity and costs before changing clinic hours. Measure incremental completed visits separately from collections on existing invoices.

The original financial projections lack a documented baseline, recovery assumptions and controls for overlap. No combined financial gain is claimed.

## Full Analysis

[Original Medium case study](https://medium.com/@qoozimjamiu21/medicare-plus-healthcare-performance-analysis-identifying-revenue-gaps-and-operational-03c224777931). This earlier write-up predates the metric review. Use the definitions above when interpreting its financial estimates and the original dashboard labels.

## Conclusion

The analysis identifies invoices for reconciliation and appointment patterns worth testing. The next steps are to recover the report snapshot, verify its status counts and match payment records before estimating recoverable cash.
