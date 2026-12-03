#  plp-da-a7-pesapap-growth-analytics

# PesaPap Growth Analytics

## Project Overview

This project analyzes synthetic PesaPap customer, transaction and experiment data to identify opportunities for customer growth, engagement, retention and conversion improvement.

The analysis uses Python, Pandas, SQLite and SQL, with statistical testing through SciPy.

## Project Objectives

- Validate customer and transaction data.
- Analyze customer distribution by county and acquisition channel.
- Evaluate product and geographic transaction performance.
- Calculate key business performance indicators.
- Segment customers using RFM analysis.
- Evaluate cohort activity and retention.
- Compare conversion performance through A/B testing.

## Project Structure

```text
plp-da-a7-pesapap-growth-analytics/
│
├── generate_data.py
├── pesapap_analysis.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── sql/
│   └── queries.sql
│
└── reports/
    └── growth_memo.md
```

## Database Tables

| Table | Description | Primary Key | Foreign Key |
|---|---|---|---|
| users | Registered customer information | user_id | None |
| transactions | Customer transaction records | txn_id | user_id references users.user_id |
| experiment | Customer experiment assignments and conversion outcomes | user_id | user_id references users.user_id |

The `experiment` table uses `user_id` as its primary key and references the `users` table.

## Tools and Technologies

- Python
- Pandas
- NumPy
- SQLite
- SQL
- SciPy
- Google Colab

## How to Run

1. Clone or download this repository.
2. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the data generator:

   ```bash
   python generate_data.py
   ```

4. Open `pesapap_analysis.ipynb` in Google Colab or Jupyter Notebook.
5. Run the notebook cells from top to bottom.

The notebook creates the SQLite database from the generated CSV files and executes the SQL analysis.

## Data Validation

The analysis identified 3,737 transactions occurring before the associated customers' registration dates. These records were excluded from valid transaction analysis while the original records were retained for auditability.

## Key Findings

- 3,000 registered users.
- 2,716 transacting customers.
- 90.53% activation rate.
- 8,263 valid transactions.
- 10,956,778 total valid transaction value.
- Send Money generated the highest total transaction value.
- Group B achieved a 13.81% conversion rate compared with 10.46% for Group A.
- The A/B experiment showed a statistically significant difference in conversion rates.

## Business Recommendation

Prioritize customer retention, strengthen customer engagement and further evaluate the Group B treatment through additional controlled testing.

## Important Note

This project uses synthetically generated data for educational and analytical purposes. Findings should not be interpreted as actual PesaPap business performance.

The business questions A–H in `sql/queries.sql` are analyst-defined because the assignment brief did not provide their exact wording.
