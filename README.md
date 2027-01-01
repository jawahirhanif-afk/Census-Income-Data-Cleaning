# Census Income Data Cleaning and Feature Engineering

## Project Overview
This project prepares the Adult Census Income dataset for analysis and machine learning. Originally completed as Task 02 of a Data Science internship at Devixo Solutions.

## Dataset
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/2/adult)
- **Original data:** 48,842 rows, 15 columns
- **Used in this project:** 5,000 rows

## Tools
Python, Google Colab, Pandas, NumPy, ucimlrepo

## Data Cleaning
- Labelled unavailable values as "Unknown"
- Final cleaned file has no empty cells or duplicate rows

## Feature Engineering
| New column | Meaning |
|---|---|
| `age_group` | Young (17–25), Adult (26–45), Middle-aged (46–65), Senior (66+) |
| `is_married` | 1 if married, otherwise 0 |
| `has_capital_gain` | 1 if capital gain is above 0 |
| `has_capital_loss` | 1 if capital loss is above 0 |
| `work_hours_group` | Low (up to 20), Normal (21–40), High (41–60), Very High (over 60) |
| `works_overtime` | 1 if working more than 40 hours per week |

## Encoding and Scaling
- One-hot encoded the categorical columns
- Converted `income` to 0 (<=50K) and 1 (>50K)
- Standardized six numerical columns

## Output Files
| File | Description |
|---|---|
| `adult_cleaned.csv` | Cleaned data with new features |
| `adult_encoded.csv` | Categories converted to numbers |
| `adult_scaled.csv` | Encoded data with scaled numerical columns |

## How to Run
1. Open the notebook in Google Colab.
2. If `ucimlrepo` is missing, run `!pip install ucimlrepo`.
3. Run all cells. The dataset downloads automatically.
