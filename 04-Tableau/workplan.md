# Admissions Data Warehouse and Reporting – Proposed Work Plan

## 1. Project Overview

The proposed project aims to centralize Zindua School's admissions data in Google BigQuery and integrate it with Metabase to simplify data analysis, reporting and dashboard development.

The admissions team will continue using Google Sheets for daily operations, while BigQuery will handle data cleaning, transformation, storage and integration across the different data sources.

## 2. Identified Issues

Following a preliminary review of the Admissions Leads Tracker, the following challenges were identified:

| Issue | Description |
|---|---|
| Fragmented data | Admissions data is distributed across multiple sheets, making consolidated reporting difficult. |
| Lack of a common identifier | There is no standardized identifier consistently used to link individuals across the admissions process. |
| Potential duplicate records | Individuals may appear multiple times within and across different sheets. |
| Inconsistent contact information | Email addresses and phone numbers require standardization to improve record matching. |
| Program and schedule representation | Program names and learning schedules are sometimes combined in a single field. |
| Inconsistent cohort formats | Cohorts are represented using codes, dates and text values. |
| Inconsistent date formats | Different date and timestamp formats are used across the sheets. |
| Missing record identifiers | Some sheets lack unique identifiers for individual applications and interviews. |
| Multiple values in one field | Some records contain multiple program selections within a single field. |
| Spreadsheet errors | Reference errors, missing values and synchronization failures require investigation. |
| Historical and redundant data | Archived, deprecated and dashboard-specific sheets require assessment to avoid double-counting. |
| Limited financial information | Payment and commission statuses are available, but explicit payment amounts are not captured in the Deposit sheet. |

## 3. Proposed Data Cleaning and Standardization

The following activities will be undertaken to improve data quality:

- **Unique identifier:** Adopt standardized email addresses as the common identifier for prospective students, subject to validation.
- **Contact information:** Clean and standardize email addresses, phone numbers and names.
- **Program names:** Standardize program names based on the official program catalogue.
- **Learning schedules:** Adopt FT (Full-time) and PT (Part-time) as standard schedule codes, while reviewing additional schedule variations.
- **Cohorts:** Standardize cohort codes and start dates using the official cohort calendar.
- **Dates:** Convert dates and timestamps into consistent formats.
- **Duplicates:** Identify duplicate individuals and activity records while retaining legitimate repeat applications and interviews.
- **Staff and statuses:** Standardize staff names, admissions statuses and payment statuses.
- **Missing and invalid data:** Establish validation and exception-handling rules.
- **Historical data:** Review and reconcile archived and deprecated records.

Data entry standards and validation rules will also be recommended to prevent recurring inconsistencies.

## 4. Proposed Solution

The proposed solution will follow the architecture below:

**Google Sheets → BigQuery → Data Cleaning and Transformation → Data Warehouse → Metabase Dashboards**

A dimensional database schema will be developed to establish relationships between the different data sources.

| Dimension Tables | Fact Tables |
|---|---|
| Leads | Marketing Leads |
| Programs and Learning Schedules | Applications |
| Cohorts | Interview Bookings |
| Staff | Interview Logs |
| Marketing Campaigns | Deposits |
| Acquisition Channels | Prospects and Waitlists |
| Dates | Walk-ins |

Email addresses will serve as the common business identifier for linking prospective students across the different admissions stages. Individual activities will have separate record identifiers to prevent unintended duplication.

## 5. Proposed Implementation Work Plan

**Estimated Duration: 4 weeks**

| Timeline | Phase | Key Activities | Expected Deliverables |
|---|---|---|---|
| Week 1 | Data Audit and Cleaning | Assess existing sheets, identify data quality issues, validate email identifiers and establish standardization rules. | Data quality assessment and cleaning framework. |
| Week 2 | Database Design | Complete data cleaning, define table relationships, design the database schema and configure BigQuery. | ERD, database schema and data dictionary. |
| Week 3 | Data Integration | Connect Google Sheets to BigQuery, implement SQL transformations, validate relationships and create reporting views. | Centralized and validated data warehouse. |
| Week 4 | Dashboard Development and Automation | Integrate Metabase, develop dashboards, automate data refreshes, test and document the solution. | Metabase dashboards, automated pipeline and documentation. |

## 6. Proposed Dashboards

| Dashboard | Key Metrics |
|---|---|
| Admissions Overview | Total leads, applications, interviews, deposits and enrolments. |
| Admissions Funnel | Conversion rates, student progression and drop-off points. |
| Marketing Performance | Leads by source, campaign performance and marketing conversions. |
| Program and Cohort Performance | Program demand, FT/PT preferences, conversions and cohort enrolments. |
| Admissions Team Performance | Assigned leads, interviews conducted, closed conversions and commission statuses. |
| Interview Analysis | Interview attendance, missed interviews and common objections. |

## 7. Expected Outcomes

- Centralized and reliable admissions data.
- Simplified joins across different admissions data sources.
- Improved data quality and consistency.
- Better visibility into the entire admissions journey.
- Reduced manual reporting and spreadsheet consolidation.
- Automated and regularly updated Metabase dashboards.
- Improved decision-making across admissions and marketing.
- A scalable data infrastructure for future reporting requirements.

## 8. Requirements Before Implementation

- Access to Google Cloud, BigQuery and Metabase.
- Confirmation of email addresses as the common lead identifier.
- Official program catalogue, learning schedules and cohort calendar.
- Confirmation of admissions status definitions and reporting KPIs.
- Agreement on data refresh frequency and access permissions.
- Approval of the proposed implementation scope and timeline.

The initial implementation will prioritize Meta Ads, Applications, Booked Interviews, Interview Logs and Deposit, with additional data sources integrated progressively.