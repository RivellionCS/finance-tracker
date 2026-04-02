# Finance Tracker

A simple command-line tool to track personal finances. Record income and expenses, view summaries for a given date range, and visualize financial activity over time.

---

## Features

- Add new transactions (income or expense) with:
  - Date
  - Amount
  - Category
  - Description
- View transactions within a specific date range.
- Display a summary including total income, total expense, and net savings.
- Plot income and expenses over time.
- Automatically creates and manages a CSV file (`finance_data.csv`) to store data.

---

## Prerequisites

- Python 3.10 or higher
- `pip` (Python package manager)

---

## Installation and Setup

Follow these steps to set up the project:

1. **Clone the repository:**

```bash
git clone https://github.com/RivellionCS/finance-tracker.git
cd finance-tracker
```

2. **Create a virtual environment**

```bash
python -m venv venv
```

3. **Activate the virtual environment**

```bash
# Linux/macOS
source venv/bin/activate

# Windows
venv\Scripts\activate
```

4. **Install Dependencies**

```bash
pip install -r requirements.txt
```

4. **Run The Python File**

```bash
python main.py
```
