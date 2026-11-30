# Deliverable 12: Simulated Data Profiling Report (D12)

**Project Title:** VELOOP Rewards Data Analyst Internship  
**Deliverable ID:** D12 — Simulated Data Profiling  
**Author:** Abhishek Pal (Data Analyst Intern)  
**Report Date:** 2026-11-30  
**Execution Standard:** Option A — Evidence-Strict Empirical Profiling  
**Data Classification:** **STRICTLY SIMULATED DATA** (Synthetic user behavior; never live VELOOP production telemetry)  
**D01–D11 Protection Status:** **LOCKED & VERIFIED UNTOUCHED** (Read-Only)  

---

## 1. Executive Summary & Scope

This document constitutes the primary analytical report for **Deliverable 12 (D12 — Simulated Data Profiling)** under the approved Option A (Evidence-Strict Profiling) execution model. All calculations, distributions, null ratios, and duplicate counts were computed directly from the source simulated workbooks without data fabrication, extrapolation, or modification of existing deliverable specifications.

### Key Takeaways:
1. **Profiled Datasets:** 9 distinct simulated datasets across two workbooks were fully profiled:
   - `VELOOP_Simulated_User_Behavior_1000.xlsx`: 7 sheets (`01_Users_1000`, `02_Sessions`, `03_Feature_Events`, `04_Daily_Activity`, `05_Task_Activity`, `06_Milestones`, `10_Event_Data_Quality_Audit`).
   - `VELoop_Rewards_Data_01.xlsx`: 2 sheets (`Users_1000_Clean`, `Users_Messy_Audit`).
2. **Referential Integrity is 100% Valid:** Zero orphan records were discovered. All child session IDs and user IDs resolve cleanly to parent dimension tables.
3. **Legitimate NULLs Contextualized:** Large null counts in `task_completed_at` (4,219 nulls / 42.85%) and `failure_reason` (6,275 nulls / 63.73%) are **state-dependent business logic nulls**, not data corruption.
4. **Missing Groups Formally Documented:** Standalone tables for **Rewards (target 5,000)**, **Wallet Ledger (target 3,500)**, **Withdrawals (target 1,200)**, and **Referrals (target 900)** are **Not Supplied** in the source workbooks. Their absence is registered in `D12_Missing_Data_Gap_Register.csv` with traceability back to D05, D06, D07, and D10.
5. **Quality Defects Isolated:** Injected duplicates (8 rows in `Users_Messy_Audit`, 10 rows in `10_Event_Data_Quality_Audit`) and null profiles were cataloged in `D12_Data_Quality_Findings.csv` to serve as baseline ground truth for Deliverable 13 (Data Quality Audit).

---

## 2. Source Data Integrity & Cryptographic Manifest Summary

Input datasets were verified for cryptographic integrity. Baseline SHA-256 hashes confirm source datasets remain immutable:

| Source File | Format | File Size | SHA-256 Checksum | Last Modified |
|---|---|---|---|---|
| `VELoop_Rewards_Data_01.xlsx` | Excel OpenXML (`.xlsx`) | 359,102 bytes | `3c7a96cec2e9d3108427ce671b1c9e4f735be416588a70cb768ab238281e0c51` | 2026-11-13T10:02:46.939808 |
| `VELOOP_Simulated_User_Behavior_1000.xlsx` | Excel OpenXML (`.xlsx`) | 6,392,144 bytes | `8a5fce38592e7256559799dafdc0f49bb82cfd9fc75a94e539c99f6518aef86f` | 2026-11-13T10:06:37.182698 |

*(Full cryptographic hashes for all 22 locked D01–D11 files are cataloged in `D12_Source_Integrity_Manifest.txt`)*.

---

## 3. High-Level Dataset Inventory

Summary of all 9 profiled datasets:

| Dataset / Sheet Name | Source Workbook | Records | Columns | Exact Duplicates | Candidate Key | Key Unique? | Null Cells (%) | Date Coverage |
|---|---|:---:|:---:|:---:|---|:---:|:---:|---|
| `Users_1000_Clean` | `VELoop_Rewards_Data_01.xlsx` | 1,000 | 28 | 0 | `user_id` | YES | 1,953 (6.98%) | 2026-04-01 to 2026-09-17 |
| `Users_Messy_Audit` | `VELoop_Rewards_Data_01.xlsx` | 1,008 | 28 | 8 | `user_id` | NO (8 Dups) | 965 (3.42%) | 2026-04-01 to 2026-09-17 |
| `01_Users_1000` | `VELOOP_Simulated_User_Behavior_1000.xlsx` | 1,000 | 16 | 0 | `user_id` | YES | 846 (5.29%) | 2026-04-01 to 2026-09-15 |
| `02_Sessions` | `VELOOP_Simulated_User_Behavior_1000.xlsx` | 7,913 | 12 | 0 | `session_id` | YES | 0 (0.0%) | Static Dimension |
| `03_Feature_Events` | `VELOOP_Simulated_User_Behavior_1000.xlsx` | 35,704 | 13 | 0 | `event_id` | YES | 0 (0.0%) | 2026-04-02 to 2026-09-15 |
| `04_Daily_Activity` | `VELOOP_Simulated_User_Behavior_1000.xlsx` | 6,667 | 17 | 0 | `Composite: user_id + activity_date` | YES | 0 (0.0%) | 2026-04-02 to 2026-09-15 |
| `05_Task_Activity` | `VELOOP_Simulated_User_Behavior_1000.xlsx` | 9,846 | 12 | 0 | `activity_id` | YES | 10,494 (8.88%) | 2026-04-02 to 2026-09-15 |
| `06_Milestones` | `VELOOP_Simulated_User_Behavior_1000.xlsx` | 4,799 | 6 | 0 | `Composite: user_id + milestone + dt` | YES | 40 (0.14%) | 2026-04-02 to 2026-09-15 |
| `10_Event_Data_Quality_Audit` | `VELOOP_Simulated_User_Behavior_1000.xlsx` | 35,714 | 13 | 10 | `event_id (injected duplicates)` | NO (10 Dups) | 0 (0.0%) | 2026-04-02 to 2026-09-15 |

---

## 4. Deep Dataset Profiles & Field-Level Distributions

Detailed breakdown of every profiled dataset, including numerical statistics, categorical frequencies, and legitimate business null interpretations.

### 4.1 Dataset: `Users_1000_Clean` (VELoop_Rewards_Data_01.xlsx)
- **Physical Location:** `VELoop_Rewards_Data_01.xlsx` -> Sheet `Users_1000_Clean`
- **Record Count:** 1,000 rows | **Column Count:** 28 columns
- **Exact Duplicate Rows:** 0
- **Candidate Primary Key:** `user_id`
- **Entity Represented:** users (clean demographics)

**Column Schema & Statistical Distributions:**

| # | Column Name | Inferred Type | Null Count (%) | Distinct Count | Summary Stats (Min / Max / Mean / Median / Std) OR Frequencies | Analytical Notes |
|---|---|---|---|---|---|---|
| 1 | `user_id` | String | 0 (0.0%) | 1,000 | VLUSR000001: 1 (0.1%); VLUSR000002: 1 (0.1%); VLUSR000003: 1 (0.1%); VLUSR000004: 1 (0.1%) | Clean |
| 2 | `full_name` | String | 0 (0.0%) | 404 | Ananya Singh: 8 (0.8%); Yash Kumar: 8 (0.8%); Neha Reddy: 7 (0.7%); Shreya Roy: 7 (0.7%) | Clean |
| 3 | `email` | String | 0 (0.0%) | 1,000 | sanjay.singh1@gmail.com: 1 (0.1%); diya.chatterjee2@gmail.com: 1 (0.1%); pooja.singh3@outlook.com: 1 (0.1%); nikhil.das4@outlook.com: 1 (0.1%) | Clean |
| 4 | `age` | Integer | 0 (0.0%) | 21 | Min: 18.0, Max: 38.0, Mean: 28.044, Med: 28.0, Std: 6.1056 | Clean |
| 5 | `gender` | String | 0 (0.0%) | 3 | Male: 343 (34.3%); Female: 331 (33.1%); Prefer not to say: 326 (32.6%) | Clean |
| 6 | `state` | String | 0 (0.0%) | 17 | Kerala: 129 (12.9%); Uttar Pradesh: 122 (12.2%); Bihar: 92 (9.2%); Odisha: 83 (8.3%) | Clean |
| 7 | `city` | String | 0 (0.0%) | 29 | Kochi: 129 (12.9%); Bhubaneswar: 83 (8.3%); Hyderabad: 63 (6.3%); Gaya: 49 (4.9%) | Clean |
| 8 | `registration_datetime` | Excel_Serial_Datetime | 0 (0.0%) | 999 | Min: 2026-04-01 02:10:00, Max: 2026-09-15 19:47:00 | Clean |
| 9 | `acquisition_source` | String | 0 (0.0%) | 7 | Organic Search: 244 (24.4%); Direct: 217 (21.7%); Social Media: 160 (16.0%); Referral: 119 (11.9%) | Clean |
| 10 | `referral_source_detail` | String | 881 (88.1%) | 1 | Friend/Family: 119 (100.0%) | Sparse (154 referral users) |
| 11 | `primary_device` | String | 0 (0.0%) | 4 | Android: 659 (65.9%); Windows: 155 (15.5%); iOS: 140 (14.0%); macOS: 46 (4.6%) | Clean |
| 12 | `platform` | String | 0 (0.0%) | 1 | Web: 1000 (100.0%) | Clean |
| 13 | `account_status` | String | 0 (0.0%) | 4 | Active: 568 (56.8%); Inactive: 283 (28.3%); Suspended: 77 (7.7%); Pending Verification: 72 (7.2%) | Clean |
| 14 | `email_verification_status` | String | 0 (0.0%) | 2 | Verified: 855 (85.5%); Pending: 145 (14.5%) | Clean |
| 15 | `onboarding_status` | String | 0 (0.0%) | 3 | Completed: 722 (72.2%); Started: 146 (14.6%); Not Started: 132 (13.2%) | Clean |
| 16 | `last_login_datetime` | Excel_Serial_Datetime | 72 (7.2%) | 899 | Min: 2026-04-15 02:51:00, Max: 2026-09-17 10:08:00 | Clean |
| 17 | `lifetime_sessions` | Integer | 0 (0.0%) | 58 | Min: 0.0, Max: 81.0, Mean: 12.866, Med: 9.0, Std: 11.1137 | Clean |
| 18 | `active_days` | Integer | 0 (0.0%) | 33 | Min: 0.0, Max: 32.0, Mean: 7.73, Med: 6.0, Std: 6.3456 | Clean |
| 19 | `xp_balance` | Integer | 0 (0.0%) | 450 | Min: 5.0, Max: 1156.0, Mean: 231.889, Med: 191.5, Std: 168.5495 | Clean |
| 20 | `referral_code` | String | 0 (0.0%) | 1,000 | VL850800: 1 (0.1%); VL201414: 1 (0.1%); VL793384: 1 (0.1%); VL356702: 1 (0.1%) | Clean |
| 21 | `days_since_registration` | Float | 0 (0.0%) | 754 | Min: -0.8, Max: 166.9, Mean: 81.334, Med: 79.4, Std: 48.7168 | Clean |
| 22 | `is_active_7d` | String | 0 (0.0%) | 2 | No: 922 (92.2%); Yes: 78 (7.8%) | Clean |
| 23 | `is_active_30d` | String | 0 (0.0%) | 2 | No: 675 (67.5%); Yes: 325 (32.5%) | Clean |
| 24 | `consent_status` | String | 0 (0.0%) | 2 | Accepted: 923 (92.3%); Pending: 77 (7.7%) | Clean |
| 25 | `marketing_opt_in` | String | 0 (0.0%) | 2 | No: 558 (55.8%); Yes: 442 (44.2%) | Clean |
| 26 | `account_created_via` | String | 0 (0.0%) | 2 | Web Registration: 661 (66.1%); Google Sign-In: 339 (33.9%) | Clean |
| 27 | `country` | String | 0 (0.0%) | 1 | India: 1000 (100.0%) | Clean |
| 28 | `[EMPTY_HEADER]` | Null | 1000 (100.0%) | 0 | Samples:  | Trailing blank Excel grid column |

### 4.2 Dataset: `Users_Messy_Audit` (VELoop_Rewards_Data_01.xlsx)
- **Physical Location:** `VELoop_Rewards_Data_01.xlsx` -> Sheet `Users_Messy_Audit`
- **Record Count:** 1,008 rows | **Column Count:** 28 columns
- **Exact Duplicate Rows:** 8
- **Candidate Primary Key:** `user_id`
- **Entity Represented:** users (messy audit variant)

**Column Schema & Statistical Distributions:**

| # | Column Name | Inferred Type | Null Count (%) | Distinct Count | Summary Stats (Min / Max / Mean / Median / Std) OR Frequencies | Analytical Notes |
|---|---|---|---|---|---|---|
| 1 | `user_id` | String | 0 (0.0%) | 1,000 | VLUSR000095: 2 (0.2%); VLUSR000217: 2 (0.2%); VLUSR000272: 2 (0.2%); VLUSR000335: 2 (0.2%) | Clean |
| 2 | `full_name` | String | 0 (0.0%) | 404 | Ananya Singh: 8 (0.79%); Yash Kumar: 8 (0.79%); Neha Reddy: 7 (0.69%); Shreya Roy: 7 (0.69%) | Clean |
| 3 | `email` | String | 0 (0.0%) | 1,000 | neha.gupta95@proton.me: 2 (0.2%); rohit.singh217@proton.me: 2 (0.2%); ananya.verma272@gmail.com: 2 (0.2%); riya.bose335@gmail.com: 2 (0.2%) | Clean |
| 4 | `age` | Integer | 1 (0.1%) | 21 | Min: 18.0, Max: 38.0, Mean: 28.0457, Med: 28.0, Std: 6.097 | Injected audit null defect |
| 5 | `gender` | String | 1 (0.1%) | 3 | Male: 345 (34.26%); Female: 332 (32.97%); Prefer not to say: 330 (32.77%) | Injected audit null defect |
| 6 | `state` | String | 0 (0.0%) | 17 | Kerala: 129 (12.8%); Uttar Pradesh: 124 (12.3%); Bihar: 93 (9.23%); Odisha: 83 (8.23%) | Clean |
| 7 | `city` | String | 1 (0.1%) | 29 | Kochi: 129 (12.81%); Bhubaneswar: 82 (8.14%); Hyderabad: 63 (6.26%); Gaya: 49 (4.87%) | Injected audit null defect |
| 8 | `registration_datetime` | Excel_Serial_Datetime | 0 (0.0%) | 999 | Min: 2026-04-01 02:10:00, Max: 2026-09-15 19:47:00 | Clean |
| 9 | `acquisition_source` | String | 1 (0.1%) | 7 | Organic Search: 245 (24.33%); Direct: 216 (21.45%); Social Media: 160 (15.89%); Referral: 123 (12.21%) | Injected audit null defect |
| 10 | `referral_source_detail` | String | 885 (87.8%) | 1 | Friend/Family: 123 (100.0%) | Sparse (154 referral users) |
| 11 | `primary_device` | String | 1 (0.1%) | 4 | Android: 662 (65.74%); Windows: 158 (15.69%); iOS: 141 (14.0%); macOS: 46 (4.57%) | Injected audit null defect |
| 12 | `platform` | String | 0 (0.0%) | 1 | Web: 1008 (100.0%) | Clean |
| 13 | `account_status` | String | 0 (0.0%) | 4 | Active: 571 (56.65%); Inactive: 288 (28.57%); Suspended: 77 (7.64%); Pending Verification: 72 (7.14%) | Clean |
| 14 | `email_verification_status` | String | 1 (0.1%) | 2 | Verified: 862 (85.6%); Pending: 145 (14.4%) | Injected audit null defect |
| 15 | `onboarding_status` | String | 1 (0.1%) | 3 | Completed: 728 (72.29%); Started: 146 (14.5%); Not Started: 133 (13.21%) | Injected audit null defect |
| 16 | `last_login_datetime` | Excel_Serial_Datetime | 73 (7.24%) | 898 | Min: 2026-04-15 02:51:00, Max: 2026-09-17 10:08:00 | Injected audit null defect |
| 17 | `lifetime_sessions` | Integer | 0 (0.0%) | 58 | Min: 0.0, Max: 81.0, Mean: 12.8323, Med: 9.0, Std: 11.1036 | Clean |
| 18 | `active_days` | Integer | 0 (0.0%) | 33 | Min: 0.0, Max: 32.0, Mean: 7.7143, Med: 6.0, Std: 6.3416 | Clean |
| 19 | `xp_balance` | Integer | 0 (0.0%) | 450 | Min: 5.0, Max: 1156.0, Mean: 231.7917, Med: 191.0, Std: 169.1307 | Clean |
| 20 | `referral_code` | String | 0 (0.0%) | 1,000 | VL291132: 2 (0.2%); VL139557: 2 (0.2%); VL989203: 2 (0.2%); VL238197: 2 (0.2%) | Clean |
| 21 | `days_since_registration` | Float | 0 (0.0%) | 754 | Min: -0.8, Max: 166.9, Mean: 81.387, Med: 79.4, Std: 48.6658 | Clean |
| 22 | `is_active_7d` | String | 0 (0.0%) | 2 | No: 930 (92.26%); Yes: 78 (7.74%) | Clean |
| 23 | `is_active_30d` | String | 0 (0.0%) | 2 | No: 680 (67.46%); Yes: 328 (32.54%) | Clean |
| 24 | `consent_status` | String | 0 (0.0%) | 2 | Accepted: 930 (92.26%); Pending: 78 (7.74%) | Clean |
| 25 | `marketing_opt_in` | String | 0 (0.0%) | 2 | No: 563 (55.85%); Yes: 445 (44.15%) | Clean |
| 26 | `account_created_via` | String | 0 (0.0%) | 2 | Web Registration: 666 (66.07%); Google Sign-In: 342 (33.93%) | Clean |
| 27 | `country` | String | 0 (0.0%) | 1 | India: 1008 (100.0%) | Clean |
| 28 | `data_environment` | String | 0 (0.0%) | 1 | SIMULATED — NOT ACTUAL VELOOP DATA: 1008 (100.0%) | Clean |

### 4.3 Dataset: `01_Users_1000` (VELOOP_Simulated_User_Behavior_1000.xlsx)
- **Physical Location:** `VELOOP_Simulated_User_Behavior_1000.xlsx` -> Sheet `01_Users_1000`
- **Record Count:** 1,000 rows | **Column Count:** 16 columns
- **Exact Duplicate Rows:** 0
- **Candidate Primary Key:** `user_id`
- **Entity Represented:** users (core behavioral dimension)

**Column Schema & Statistical Distributions:**

| # | Column Name | Inferred Type | Null Count (%) | Distinct Count | Summary Stats (Min / Max / Mean / Median / Std) OR Frequencies | Analytical Notes |
|---|---|---|---|---|---|---|
| 1 | `user_id` | String | 0 (0.0%) | 1,000 | VLUSR000001: 1 (0.1%); VLUSR000002: 1 (0.1%); VLUSR000003: 1 (0.1%); VLUSR000004: 1 (0.1%) | Clean |
| 2 | `full_name` | String | 0 (0.0%) | 606 | Aditya Patel: 5 (0.5%); Nisha Sinha: 5 (0.5%); Rohan Thakur: 4 (0.4%); Tanya Chatterjee: 4 (0.4%) | Clean |
| 3 | `email` | String | 0 (0.0%) | 1,000 | aditya.patel1@proton.me: 1 (0.1%); ananya.sinha2@proton.me: 1 (0.1%); sakshi.verma3@proton.me: 1 (0.1%); sakshi.pandey4@gmail.com: 1 (0.1%) | Clean |
| 4 | `age` | Integer | 0 (0.0%) | 22 | Min: 18.0, Max: 39.0, Mean: 28.52, Med: 28.0, Std: 6.3529 | Clean |
| 5 | `gender` | String | 0 (0.0%) | 3 | Male: 343 (34.3%); Female: 336 (33.6%); Prefer not to say: 321 (32.1%) | Clean |
| 6 | `state` | String | 0 (0.0%) | 18 | Karnataka: 119 (11.9%); West Bengal: 118 (11.8%); Kerala: 92 (9.2%); Haryana: 86 (8.6%) | Clean |
| 7 | `city` | String | 0 (0.0%) | 50 | Raipur: 73 (7.3%); Mangaluru: 46 (4.6%); Kolkata: 44 (4.4%); Faridabad: 43 (4.3%) | Clean |
| 8 | `registration_datetime` | Excel_Serial_Datetime | 0 (0.0%) | 1,000 | Min: 2026-04-01 02:00:41, Max: 2026-09-15 20:26:50 | Clean |
| 9 | `acquisition_source` | String | 0 (0.0%) | 7 | Organic Search: 258 (25.8%); Direct: 194 (19.4%); Social Media: 162 (16.2%); Referral: 154 (15.4%) | Clean |
| 10 | `referral_source_detail` | String | 846 (84.6%) | 1 | Friend/Family: 154 (100.0%) | Sparse (154 referral users) |
| 11 | `primary_device` | String | 0 (0.0%) | 4 | Android: 675 (67.5%); Windows: 148 (14.8%); iOS: 125 (12.5%); macOS: 52 (5.2%) | Clean |
| 12 | `platform` | String | 0 (0.0%) | 1 | Web: 1000 (100.0%) | Clean |
| 13 | `account_status` | String | 0 (0.0%) | 4 | Active: 602 (60.2%); Inactive: 248 (24.8%); Pending Verification: 84 (8.4%); Suspended: 66 (6.6%) | Clean |
| 14 | `verification_status` | String | 0 (0.0%) | 2 | Verified: 851 (85.1%); Pending: 149 (14.9%) | Clean |
| 15 | `onboarding_status` | String | 0 (0.0%) | 3 | Completed: 685 (68.5%); Started: 162 (16.2%); Not Started: 153 (15.3%) | Clean |
| 16 | `referral_code` | String | 0 (0.0%) | 998 | VL644238: 2 (0.2%); VL901676: 2 (0.2%); VL187495: 1 (0.1%); VL870310: 1 (0.1%) | Clean |

### 4.4 Dataset: `02_Sessions` (VELOOP_Simulated_User_Behavior_1000.xlsx)
- **Physical Location:** `VELOOP_Simulated_User_Behavior_1000.xlsx` -> Sheet `02_Sessions`
- **Record Count:** 7,913 rows | **Column Count:** 12 columns
- **Exact Duplicate Rows:** 0
- **Candidate Primary Key:** `session_id`
- **Entity Represented:** sessions (interactive sessions)

**Column Schema & Statistical Distributions:**

| # | Column Name | Inferred Type | Null Count (%) | Distinct Count | Summary Stats (Min / Max / Mean / Median / Std) OR Frequencies | Analytical Notes |
|---|---|---|---|---|---|---|
| 1 | `session_id` | String | 0 (0.0%) | 7,913 | SESS0000001: 1 (0.01%); SESS0000002: 1 (0.01%); SESS0000003: 1 (0.01%); SESS0000004: 1 (0.01%) | Clean |
| 2 | `user_id` | String | 0 (0.0%) | 984 | VLUSR000495: 33 (0.42%); VLUSR000110: 32 (0.4%); VLUSR000154: 32 (0.4%); VLUSR000417: 31 (0.39%) | Clean |
| 3 | `session_start` | Float | 0 (0.0%) | 7,874 | Min: 46114.8434, Max: 46280.9259, Mean: 46240.3808, Med: 46251.4996, Std: 36.4608 | Clean |
| 4 | `session_end` | Float | 0 (0.0%) | 7,905 | Min: 46114.8451, Max: 46280.9265, Mean: 46240.3814, Med: 46251.5008, Std: 36.4608 | Clean |
| 5 | `session_duration_seconds` | Integer | 0 (0.0%) | 207 | Min: 20.0, Max: 470.0, Mean: 51.8131, Med: 42.0, Std: 34.148 | Clean |
| 6 | `device` | String | 0 (0.0%) | 4 | Android: 5414 (68.42%); Windows: 1115 (14.09%); iOS: 932 (11.78%); macOS: 452 (5.71%) | Clean |
| 7 | `platform` | String | 0 (0.0%) | 1 | Web: 7913 (100.0%) | Clean |
| 8 | `entry_point` | String | 0 (0.0%) | 6 | Direct Feature: 1376 (17.39%); Notification: 1352 (17.09%); Home: 1346 (17.01%); Wallet: 1318 (16.66%) | Clean |
| 9 | `exit_feature` | String | 0 (0.0%) | 16 | Daily Reward: 533 (6.74%); Watch Ads: 524 (6.62%); Referral: 522 (6.6%); Follow & Earn: 516 (6.52%) | Clean |
| 10 | `events_in_session` | Integer | 0 (0.0%) | 33 | Min: 1.0, Max: 34.0, Mean: 10.4365, Med: 9.0, Std: 6.107 | Clean |
| 11 | `features_used_count` | Integer | 0 (0.0%) | 6 | Min: 1.0, Max: 6.0, Mean: 3.2152, Med: 3.0, Std: 1.6931 | Clean |
| 12 | `session_status` | String | 0 (0.0%) | 1 | Completed: 7913 (100.0%) | Clean |

### 4.5 Dataset: `03_Feature_Events` (VELOOP_Simulated_User_Behavior_1000.xlsx)
- **Physical Location:** `VELOOP_Simulated_User_Behavior_1000.xlsx` -> Sheet `03_Feature_Events`
- **Record Count:** 35,704 rows | **Column Count:** 13 columns
- **Exact Duplicate Rows:** 0
- **Candidate Primary Key:** `event_id`
- **Entity Represented:** events (event telemetry)

**Column Schema & Statistical Distributions:**

| # | Column Name | Inferred Type | Null Count (%) | Distinct Count | Summary Stats (Min / Max / Mean / Median / Std) OR Frequencies | Analytical Notes |
|---|---|---|---|---|---|---|
| 1 | `event_id` | String | 0 (0.0%) | 35,704 | EVT00000001: 1 (0.0%); EVT00000002: 1 (0.0%); EVT00000003: 1 (0.0%); EVT00000004: 1 (0.0%) | Clean |
| 2 | `user_id` | String | 0 (0.0%) | 984 | VLUSR000425: 131 (0.37%); VLUSR000694: 127 (0.36%); VLUSR000744: 127 (0.36%); VLUSR000294: 124 (0.35%) | Clean |
| 3 | `session_id` | String | 0 (0.0%) | 7,611 | SESS0004663: 120 (0.34%); SESS0005091: 120 (0.34%); SESS0001268: 107 (0.3%); SESS0005585: 107 (0.3%) | Clean |
| 4 | `event_datetime` | Excel_Serial_Datetime | 0 (0.0%) | 32,194 | Min: 2026-04-02 20:14:31, Max: 2026-09-15 22:13:50 | Clean |
| 5 | `feature_name` | String | 0 (0.0%) | 15 | Watch Ads: 3126 (8.76%); Missions: 2780 (7.79%); Streak Rewards: 2734 (7.66%); CAPTCHA: 2733 (7.65%) | Clean |
| 6 | `event_name` | String | 0 (0.0%) | 35 | wallet_viewed: 2172 (6.08%); leaderboard_viewed: 1836 (5.14%); exchange_viewed: 1690 (4.73%); tap_completed: 1327 (3.72%) | Clean |
| 7 | `event_status` | String | 0 (0.0%) | 4 | Started: 18628 (52.17%); Success: 14428 (40.41%); Abandoned: 1764 (4.94%); Failed: 884 (2.48%) | Clean |
| 8 | `device` | String | 0 (0.0%) | 4 | Android: 24008 (67.24%); Windows: 5328 (14.92%); iOS: 4426 (12.4%); macOS: 1942 (5.44%) | Clean |
| 9 | `platform` | String | 0 (0.0%) | 1 | Web: 35704 (100.0%) | Clean |
| 10 | `acquisition_source` | String | 0 (0.0%) | 7 | Organic Search: 8676 (24.3%); Direct: 6627 (18.56%); Social Media: 5771 (16.16%); Referral: 5632 (15.77%) | Clean |
| 11 | `sequence_number` | Integer | 0 (0.0%) | 33 | Min: 1.0, Max: 34.0, Mean: 5.8477, Med: 5.0, Std: 4.6935 | Clean |
| 12 | `reward_related_flag` | String | 0 (0.0%) | 2 | Yes: 18834 (52.75%); No: 16870 (47.25%) | Clean |
| 13 | `xp_related_flag` | String | 0 (0.0%) | 2 | No: 25931 (72.63%); Yes: 9773 (27.37%) | Clean |

### 4.6 Dataset: `04_Daily_Activity` (VELOOP_Simulated_User_Behavior_1000.xlsx)
- **Physical Location:** `VELOOP_Simulated_User_Behavior_1000.xlsx` -> Sheet `04_Daily_Activity`
- **Record Count:** 6,667 rows | **Column Count:** 17 columns
- **Exact Duplicate Rows:** 0
- **Candidate Primary Key:** `Composite: user_id + activity_date`
- **Entity Represented:** daily_activity (daily rollups)

**Column Schema & Statistical Distributions:**

| # | Column Name | Inferred Type | Null Count (%) | Distinct Count | Summary Stats (Min / Max / Mean / Median / Std) OR Frequencies | Analytical Notes |
|---|---|---|---|---|---|---|
| 1 | `user_id` | String | 0 (0.0%) | 984 | VLUSR000056: 28 (0.42%); VLUSR000152: 27 (0.4%); VLUSR000417: 27 (0.4%); VLUSR000106: 26 (0.39%) | Clean |
| 2 | `activity_date` | Excel_Serial_Datetime | 0 (0.0%) | 164 | Min: 2026-04-02 00:00:00, Max: 2026-09-15 00:00:00 | Clean |
| 3 | `session_count` | Integer | 0 (0.0%) | 10 | Min: 1.0, Max: 10.0, Mean: 1.1422, Med: 1.0, Std: 0.5385 | Clean |
| 4 | `session_duration_minutes` | Float | 0 (0.0%) | 249 | Min: 0.8, Max: 128.2, Mean: 4.7952, Med: 3.8, Std: 5.7718 | Clean |
| 5 | `event_count` | Integer | 0 (0.0%) | 62 | Min: 1.0, Max: 120.0, Mean: 5.3553, Med: 4.0, Std: 6.1609 | Clean |
| 6 | `feature_count` | Integer | 0 (0.0%) | 15 | Min: 1.0, Max: 15.0, Mean: 4.0972, Med: 4.0, Std: 2.4371 | Clean |
| 7 | `task_count` | Integer | 0 (0.0%) | 34 | Min: 0.0, Max: 51.0, Mean: 2.0862, Med: 2.0, Std: 2.6496 | Clean |
| 8 | `completed_task_count` | Integer | 0 (0.0%) | 24 | Min: 0.0, Max: 38.0, Mean: 0.7806, Med: 0.0, Std: 1.5985 | Clean |
| 9 | `reward_activity_count` | Integer | 0 (0.0%) | 43 | Min: 0.0, Max: 69.0, Mean: 2.825, Med: 2.0, Std: 3.4556 | Clean |
| 10 | `xp_activity_count` | Integer | 0 (0.0%) | 29 | Min: 0.0, Max: 35.0, Mean: 1.4659, Med: 1.0, Std: 1.9717 | Clean |
| 11 | `streak_activity` | String | 0 (0.0%) | 2 | No: 4603 (69.04%); Yes: 2064 (30.96%) | Clean |
| 12 | `daily_reward_claimed` | String | 0 (0.0%) | 2 | No: 4764 (71.46%); Yes: 1903 (28.54%) | Clean |
| 13 | `mission_activity` | String | 0 (0.0%) | 2 | No: 4605 (69.07%); Yes: 2062 (30.93%) | Clean |
| 14 | `spin_activity` | String | 0 (0.0%) | 2 | No: 4839 (72.58%); Yes: 1828 (27.42%) | Clean |
| 15 | `referral_activity` | String | 0 (0.0%) | 2 | No: 4754 (71.31%); Yes: 1913 (28.69%) | Clean |
| 16 | `wallet_activity` | String | 0 (0.0%) | 2 | No: 4981 (74.71%); Yes: 1686 (25.29%) | Clean |
| 17 | `active_flag` | String | 0 (0.0%) | 1 | Yes: 6667 (100.0%) | Clean |

### 4.7 Dataset: `05_Task_Activity` (VELOOP_Simulated_User_Behavior_1000.xlsx)
- **Physical Location:** `VELOOP_Simulated_User_Behavior_1000.xlsx` -> Sheet `05_Task_Activity`
- **Record Count:** 9,846 rows | **Column Count:** 12 columns
- **Exact Duplicate Rows:** 0
- **Candidate Primary Key:** `activity_id`
- **Entity Represented:** task_activity (earning attempts)

**Column Schema & Statistical Distributions:**

| # | Column Name | Inferred Type | Null Count (%) | Distinct Count | Summary Stats (Min / Max / Mean / Median / Std) OR Frequencies | Analytical Notes |
|---|---|---|---|---|---|---|
| 1 | `activity_id` | String | 0 (0.0%) | 9,846 | ACT0000001: 1 (0.01%); ACT0000002: 1 (0.01%); ACT0000003: 1 (0.01%); ACT0000004: 1 (0.01%) | Clean |
| 2 | `user_id` | String | 0 (0.0%) | 984 | VLUSR000536: 21 (0.21%); VLUSR000064: 20 (0.2%); VLUSR000555: 19 (0.19%); VLUSR000413: 19 (0.19%) | Clean |
| 3 | `task_id` | String | 0 (0.0%) | 80 | TASK0037: 151 (1.53%); TASK0058: 143 (1.45%); TASK0078: 142 (1.44%); TASK0070: 139 (1.41%) | Clean |
| 4 | `task_category` | String | 0 (0.0%) | 8 | Advertisement: 2203 (22.37%); App Task: 1327 (13.48%); Survey: 1259 (12.79%); CAPTCHA: 1143 (11.61%) | Clean |
| 5 | `task_viewed_at` | Excel_Serial_Datetime | 0 (0.0%) | 9,091 | Min: 2026-04-02 20:14:41, Max: 2026-09-15 21:51:40 | Clean |
| 6 | `task_started_at` | Excel_Serial_Datetime | 0 (0.0%) | 9,768 | Min: 2026-04-02 20:16:07, Max: 2026-09-15 21:52:35 | Clean |
| 7 | `task_completed_at` | Excel_Serial_Datetime | 4219 (42.85%) | 5,616 | Min: 2026-04-02 20:20:46, Max: 2026-09-15 21:59:48 | Legitimate Null for incomplete tasks |
| 8 | `task_status` | String | 0 (0.0%) | 4 | Completed: 5627 (57.15%); Abandoned: 2051 (20.83%); Failed: 1520 (15.44%); Pending: 648 (6.58%) | Clean |
| 9 | `failure_reason` | String | 6275 (63.73%) | 5 | Validation failed: 732 (20.5%); Task unavailable: 722 (20.22%); Timeout: 710 (19.88%); Incomplete action: 706 (19.77%) | Conditional Null; populated for failed/abandoned |
| 10 | `reward_status` | String | 0 (0.0%) | 3 | Credited: 5627 (57.15%); Not Credited: 3571 (36.27%); Pending: 648 (6.58%) | Categorical claim only; financial fields absent |
| 11 | `device` | String | 0 (0.0%) | 4 | Android: 6656 (67.6%); Windows: 1431 (14.53%); iOS: 1254 (12.74%); macOS: 505 (5.13%) | Clean |
| 12 | `session_id` | String | 0 (0.0%) | 4,612 | SESS0000281: 18 (0.18%); SESS0004258: 18 (0.18%); SESS0001268: 17 (0.17%); SESS0003496: 16 (0.16%) | Clean |

### 4.8 Dataset: `06_Milestones` (VELOOP_Simulated_User_Behavior_1000.xlsx)
- **Physical Location:** `VELOOP_Simulated_User_Behavior_1000.xlsx` -> Sheet `06_Milestones`
- **Record Count:** 4,799 rows | **Column Count:** 6 columns
- **Exact Duplicate Rows:** 0
- **Candidate Primary Key:** `Composite: user_id + milestone + dt`
- **Entity Represented:** milestones (user achievements)

**Column Schema & Statistical Distributions:**

| # | Column Name | Inferred Type | Null Count (%) | Distinct Count | Summary Stats (Min / Max / Mean / Median / Std) OR Frequencies | Analytical Notes |
|---|---|---|---|---|---|---|
| 1 | `user_id` | String | 0 (0.0%) | 1,000 | VLUSR000024: 9 (0.19%); VLUSR000056: 9 (0.19%); VLUSR000073: 9 (0.19%); VLUSR000085: 9 (0.19%) | Clean |
| 2 | `milestone_type` | String | 0 (0.0%) | 12 | first_feature_use: 423 (8.81%); seventh_active_day: 421 (8.77%); third_active_day: 416 (8.67%); first_referral_activity: 406 (8.46%) | Clean |
| 3 | `milestone_datetime` | Excel_Serial_Datetime | 0 (0.0%) | 4,452 | Min: 2026-04-02 08:18:00, Max: 2026-09-15 22:13:28 | Clean |
| 4 | `milestone_value` | Integer | 0 (0.0%) | 100 | Min: 1.0, Max: 100.0, Mean: 50.6001, Med: 51.0, Std: 28.7971 | Clean |
| 5 | `source_event` | String | 0 (0.0%) | 36 | wallet_viewed: 282 (5.88%); leaderboard_viewed: 275 (5.73%); exchange_viewed: 228 (4.75%); tap_started: 181 (3.77%) | Clean |
| 6 | `session_id` | String | 40 (0.83%) | 3,248 | SESS0001116: 9 (0.19%); SESS0001268: 9 (0.19%); SESS0004627: 9 (0.19%); SESS0004663: 9 (0.19%) | Clean |

### 4.9 Dataset: `10_Event_Data_Quality_Audit` (VELOOP_Simulated_User_Behavior_1000.xlsx)
- **Physical Location:** `VELOOP_Simulated_User_Behavior_1000.xlsx` -> Sheet `10_Event_Data_Quality_Audit`
- **Record Count:** 35,714 rows | **Column Count:** 13 columns
- **Exact Duplicate Rows:** 10
- **Candidate Primary Key:** `event_id (injected duplicates)`
- **Entity Represented:** events (audit telemetry)

**Column Schema & Statistical Distributions:**

| # | Column Name | Inferred Type | Null Count (%) | Distinct Count | Summary Stats (Min / Max / Mean / Median / Std) OR Frequencies | Analytical Notes |
|---|---|---|---|---|---|---|
| 1 | `event_id` | String | 0 (0.0%) | 35,704 | EVT00006040: 2 (0.01%); EVT00006379: 2 (0.01%); EVT00011275: 2 (0.01%); EVT00014772: 2 (0.01%) | Clean |
| 2 | `user_id` | String | 0 (0.0%) | 984 | VLUSR000425: 131 (0.37%); VLUSR000694: 127 (0.36%); VLUSR000744: 127 (0.36%); VLUSR000294: 124 (0.35%) | Clean |
| 3 | `session_id` | String | 0 (0.0%) | 7,611 | SESS0004663: 120 (0.34%); SESS0005091: 120 (0.34%); SESS0001268: 107 (0.3%); SESS0005585: 107 (0.3%) | Clean |
| 4 | `event_datetime` | Excel_Serial_Datetime | 0 (0.0%) | 32,194 | Min: 2026-04-02 20:14:31, Max: 2026-09-15 22:13:50 | Clean |
| 5 | `feature_name` | String | 0 (0.0%) | 20 | Watch Ads: 3126 (8.75%); Missions: 2780 (7.78%); Streak Rewards: 2735 (7.66%); CAPTCHA: 2733 (7.65%) | Clean |
| 6 | `event_name` | String | 0 (0.0%) | 35 | wallet_viewed: 2172 (6.08%); leaderboard_viewed: 1836 (5.14%); exchange_viewed: 1691 (4.73%); tap_completed: 1327 (3.72%) | Clean |
| 7 | `event_status` | String | 0 (0.0%) | 5 | Started: 18632 (52.17%); Success: 14430 (40.4%); Abandoned: 1764 (4.94%); Failed: 884 (2.48%) | Clean |
| 8 | `device` | String | 0 (0.0%) | 4 | Android: 24011 (67.23%); Windows: 5331 (14.93%); iOS: 4428 (12.4%); macOS: 1944 (5.44%) | Clean |
| 9 | `platform` | String | 0 (0.0%) | 1 | Web: 35714 (100.0%) | Clean |
| 10 | `acquisition_source` | String | 0 (0.0%) | 7 | Organic Search: 8677 (24.3%); Direct: 6631 (18.57%); Social Media: 5772 (16.16%); Referral: 5634 (15.78%) | Clean |
| 11 | `sequence_number` | Integer | 0 (0.0%) | 33 | Min: 1.0, Max: 34.0, Mean: 5.8473, Med: 5.0, Std: 4.6932 | Clean |
| 12 | `reward_related_flag` | String | 0 (0.0%) | 2 | Yes: 18842 (52.76%); No: 16872 (47.24%) | Clean |
| 13 | `xp_related_flag` | String | 0 (0.0%) | 2 | No: 25938 (72.63%); Yes: 9776 (27.37%) | Clean |

---

## 5. Cross-Dataset Relational & Integrity Profiling

*(Full join diagnostics and cohort analyses are documented in [`D12_Cross_Dataset_Profiling.md`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/12_simulated_data_profiling/D12_Cross_Dataset_Profiling.md))*. Key cross-dataset findings:

### 5.1 User Population & Active Cohorts
- **Parent Dimension:** Exactly 1,000 users exist in `01_Users_1000` (`VLUSR000001`–`VLUSR001000`).
- **Active Users:** Exactly **984 distinct users** have records across sessions, events, daily rollups, and tasks.
- **Inactive Users:** Exactly **16 registered users (1.60%)** have zero interactive sessions or events. They are present in registration milestones (`06_Milestones`), capturing non-activated users.
- **Referential Integrity:** 100% clean — zero orphan user records exist in any child table.

### 5.2 Session Reference Mapping
- **Parent Dimension:** 7,913 unique sessions exist in `02_Sessions` (`SESS0000001`–`SESS0007913`).
- **Child Usage:** 7,611 sessions referenced in `03_Feature_Events`, 4,612 in `05_Task_Activity`, 3,248 in `06_Milestones`.
- **Orphan Sessions:** **0 orphan records** across all tables.
- **Zero-Event Sessions:** 302 sessions (3.82%) have zero recorded feature events, reflecting immediate app bounces.

### 5.3 Task Completion Timing & Status Decoupling
- **5,627 Completed Tasks:** 100% have populated `task_completed_at` timestamps with logical sequence: `viewed <= started <= completed`.
- **4,219 Incomplete Tasks:** 100% have `task_completed_at = null`, verifying state-dependent timestamp integrity.
- **Decoupling Violation (GAP-002):** 100% of Completed tasks are flagged `reward_status = 'Credited'`, but **zero reward amount or ledger deposit records exist**.

---

## 6. Missing Dataset Groups Analysis

*(Cataloged in [`D12_Missing_Data_Gap_Register.csv`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/12_simulated_data_profiling/D12_Missing_Data_Gap_Register.csv))*. Four expected dataset groups are **Not Supplied** in the source simulated workbooks:

| Target Dataset Group | Target Records | Actual Status | Root Source & Blocked Scope | Analytical Impact & Feasibility Blockers |
|---|:---:|---|---|---|
| **Rewards Ledger** | 5,000 | **Not Supplied** | Work Package C / D05 / GAP-002 | Cannot calculate actual currency credited, reward latency (KPI-E04), gross vs net volume (KPI-E05), or reversal rates (KPI-E07). |
| **Wallet Ledger** | 3,500 | **Not Supplied** | Work Package D / D06 / GAP-003, GAP-004 | Cannot audit user balance solvency, double-entry ledgers, exchange conversion volume (DCM-020), or corrections. |
| **Withdrawals** | 1,200 | **Not Supplied** | Work Package D / D06 / SF1 / GAP-005 | All 10 D06 Withdrawal KPIs (requests, processing times, completion rates, queue backlogs) are non-computable. |
| **Referrals Graph** | 900 | **Not Supplied** | Work Package E / D07 / SG1 / GAP-006 | Directional referral networks, viral K-factor, and referral fraud loop detection cannot be derived. |

---

## 7. Analytical Readiness & KPI Feasibility Assessment

Implications for downstream Deliverables 18 (Analytics Readiness) and 20 (Implementation Backlog):
1. **Behavioral Analytics (Users, Sessions, Events, Tasks, Milestones):** **READINESS HIGH / OPERATIONAL**.
   - User retention cohorts (D04), session durations, task funnel conversion rates (KPI-E01), failure category profiling (SE1), and event telemetry volumes can be computed with 100% mathematical precision from supplied data.
2. **Financial, Balance, & Payout Analytics:** **READINESS BLOCKED: DATA**.
   - All wallet, currency exchange, reward financial volume, and withdrawal lifecycle metrics cannot be reported as production or simulated performance figures until transactional data is instrumented or supplied.

---

## 8. Summary of Findings by Governance Tier

| Governance Tier | Categorized Item | Empirical Ground Truth / Analytical Verdict |
|---|---|---|
| **Verified Findings** | User Overlap & Count | 1,000 unique users; exactly 984 active, exactly 16 zero-session users. |
| **Verified Findings** | Referential Integrity | 100% clean user and session joins; 0 orphan records in any behavioral table. |
| **Verified Findings** | Timestamp Consistency | 100% of completed tasks have completion timestamps; 100% of incomplete tasks have null timestamps. |
| **Verified Findings** | Quality Defect Count | Injected flaws verified: 8 duplicate rows in `Users_Messy_Audit`, 10 duplicate rows in `10_Event_Data_Quality_Audit`. |
| **Assumptions** | Inactive User Cohort | The 16 zero-session users reflect standard top-of-funnel onboarding drop-off. |
| **Assumptions** | Zero-Event Sessions | 302 sessions with 0 events reflect rapid app bounces or session start timeouts. |
| **Proposed Interpretations** | Task 'Credited' Flag | `reward_status = 'Credited'` represents a user-facing completion claim, not an audited ledger settlement. |
| **Not Supplied / Not Computable** | Standalone Rewards | Target 5,000 records absent; financial reward volume cannot be computed. |
| **Not Supplied / Not Computable** | Wallet Ledger | Target 3,500 records absent; wallet balances and double-entry auditing cannot be validated. |
| **Not Supplied / Not Computable** | Withdrawal Records | Target 1,200 records absent; all 10 D06 withdrawal KPIs are non-computable. |
| **Not Supplied / Not Computable** | Referral Attribution | Target 900 records absent; directional referral graphs cannot be analyzed. |

---

## 9. Deliverable Protection Audit (D01–D11)

In strict compliance with project governance instructions:
- Deliverables **D01 through D11** remain completely **LOCKED and UNTOUCHED**.
- All 22 approved deliverable files and registers were verified bit-for-bit against their pre-execution SHA-256 hashes.
- No source dataset, register (`progress_tracker.csv`), or tracker was modified.
- All Deliverable 12 artifacts reside exclusively inside `submission\12_simulated_data_profiling\`.