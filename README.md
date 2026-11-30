# Student Budget Planner

A beginner-friendly Python terminal application for planning a monthly student budget and comparing planned spending with actual transactions.

## Features
- Menu-driven terminal interface
- Add, view, edit, delete, and search transactions
- Record both income and expenses
- Set monthly category budgets
- Compare planned vs. actual spending
- Validate dates, amounts, and menu choices
- Persist data locally in JSON and CSV
- Import legacy CSV files with row-level error messages
- Export monthly TXT and Markdown reports
- Generate category spending charts with Matplotlib

## Requirements
- Python 3.10+
- Matplotlib (for charts only)

## Setup
Open a terminal in this project folder:

```bash
python -m venv .venv
```

Activate the environment:

**Windows**
```bash
.venv\Scripts\activate
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies:
```bash
pip install -r requirements.txt
```

Run:
```bash
python main.py
```

## Data files
- `data/expenses.json` - main transaction storage
- `data/expenses.csv` - CSV copy of transactions
- `data/budgets.json` - monthly category budget limits
- `reports/` - generated text and Markdown reports
- `charts/` - generated PNG charts

The application creates missing data files automatically.

## CSV import format
The CSV file must contain these headers:

```csv
date,category,description,amount,kind
2026-11-01,Food,Lunch,120,expense
2026-11-02,Education,Book,450,expense
2026-11-03,Part-time work,Campus shift,1500,income
```

`date` must use `YYYY-MM-DD`, `amount` must be greater than zero, and `kind` must be `expense` or `income`.

## Demo flow
1. Run `python main.py`.
2. Add an expense and an income record.
3. Set a category budget (for example, Food = 3000).
4. Open Monthly summary and compare planned vs. actual.
5. Export a report and generate a chart.
6. Exit and relaunch to demonstrate saved data.

## Suggested presentation
Explain the problem, show the menu, add sample records, demonstrate invalid input handling, show the monthly comparison, then show the exported report and chart. Finally, restart the app to prove local persistence.

## Project structure
```text
student_budget_planner/
├── main.py
├── requirements.txt
├── README.md
├── budget_planner/
│   ├── __init__.py
│   ├── cli.py
│   ├── logic.py
│   ├── reports.py
│   └── storage.py
├── data/
│   ├── expenses.json
│   ├── expenses.csv
│   └── budgets.json
├── reports/
└── charts/
```
