# Student Dropout Dataset

## Description
This dataset simulates student dropout prediction using synthetic data.

## Variables

### Demographic
- age: 16–30
- gender: Male/Female
- origin: Urban/Rural

### Academic
- high_school_grade: 2.0–5.0
- admission_test: 0–100
- first_semester_grade: 1.0–5.0

### Financial
- socioeconomic_level: 1–5
- scholarship: Yes/No
- loan: Yes/No

### Output
- dropout: Yes/No

## Data Issues
- 5% null values were introduced randomly across all variables to simulate missing data.
- 2% outliers were introduced in the "first_semester_grade" variable by assigning extreme values (value = 10), exceeding the normal range.
