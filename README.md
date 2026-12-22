Clean Transaction Records

Data Analyst Internship – Swynex Technologies

1. Project Overview

The objective of this project is to clean retail sales transaction records, identify duplicate records, validate dates and prices, and separate invalid records into quarantine sheets.

2. Tools Used

- Microsoft Excel
- Power Query
- GitHub

3. Data Cleaning Process

Step 1: Duplicate Removal

- Original records: 525
- Accepted records: 500
- Duplicate records removed: 25

Step 2: Date Validation

- Records checked: 500
- Valid records: 490
- Invalid dates: 10
- Invalid records moved to Date_Quarantine.

Step 3: Price Validation

- Records checked: 500
- Accepted records: 492
- Missing price records: 8
- Invalid records moved to Price_Quarantine.

4. Quality Log

A Quality_Log sheet was created to record:

- Validation check
- Original records
- Accepted records
- Rejected records
- Expected result
- Observed result
- Validation status

5. Validation Evidence

Screenshots were captured to demonstrate:

- Duplicate removal
- Date validation
- Price validation
- Date quarantine
- Price quarantine
- Quality log

6. Assumptions

- Duplicate transaction records were removed.
- Invalid dates were separated for review.
- Missing prices were treated as invalid records.
- Quarantined records were kept separately from accepted records.

7. Limitations

- Missing prices could not be corrected without source information.
- Invalid dates require further review.
- Quarantined records were not included in the accepted records for their respective validation checks.

8. Conclusion

The retail sales dataset was processed through duplicate removal, date validation, and price validation. Invalid records were separated into quarantine sheets, and validation results were documented in the Quality_Log sheet.

The working Excel file and validation evidence are maintained separately for review.
