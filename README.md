# Task 1: Data Cleaning and Preprocessing — Medical Appointment No Shows

**Elevate Labs Data Analyst Internship** | **Tool Used:** Microsoft Excel  
**Dataset:** Medical Appointment No Shows (`KaggleV2-May-2016.csv`)

---

## Objective
Clean and preprocess the raw `KaggleV2-May-2016.csv` healthcare appointment dataset (`110,527` rows, `14` columns) in Microsoft Excel and document the cleaning workflow and quality checks.

---

## Deliverable Included
- **`Medical_Appointment_Data_Cleaning completed.xlsx`** — Excel workbook containing:
  - `Raw_data`: Original unmodified dataset (`110,527` rows, `14` columns)
  - `cleaned_data`: Cleaned, standardized dataset (`110,526` rows)
  - `Quality_check`: Missing-value checks (`COUNTBLANK`), gender counts, and health condition/indicator count tables

---

## Cleaning Steps & Quality Checks Performed
- Renamed headers to uniform `snake_case` and fixed spelling typos (`Hipertension` → `hypertension`, `Handcap` → `handicap`, `No-show` → `no_show`).
- Verified `0` missing values across all columns (`COUNTBLANK`) and `0` exact duplicate rows (`Remove Duplicates`).
- Trimmed spaces (`TRIM`) and standardized `gender` values from `F`/`M` to `Female`/`Male`.
- Removed `1` invalid negative age row (`age = -1`, `appointment_id` `5775010`), retained `3,539` infant rows (`age = 0`), noted `5` date-order anomalies (`appointment_day` earlier than `scheduled_day`), and formatted IDs and `dd-mm-yyyy` dates cleanly.

---

## Summary Counts (`cleaned_data` — 110,526 Rows)

### Gender Count
| Gender | Count |
| :--- | :---: |
| Male | 38,687 |
| Female | 71,839 |

### Condition & Indicator Counts (`0` vs. `1`)
| Condition / Indicator | NO (`0`) | Yes (`1`) |
| :--- | :---: | :---: |
| Hypertension | 88,725 | 21,801 |
| Diabetes | 102,583 | 7,943 |
| Alcoholism | 107,166 | 3,360 |
| Handicap | 108,285 | 2,042 |
