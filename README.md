[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/FdVrU54p)
# Hospital Admission Records Analysis


## Team Members
- Ameer (Data Analyst)
- Sarah Johnson (Data Engineer)
- Omar Khalid (Project Lead)

---

## Project Overview

This project analyzes hospital admission records to identify patterns in patient intake, diagnoses, and length of stay. The analysis is intended to support hospital administrators in making data-driven decisions — such as optimizing bed allocation, improving patient flow, and reducing admission wait times. The final output will be a set of visualizations and summary statistics derived from historical admission data.

---
## Data Sources

This project uses historical hospital admission records containing patient intake 
information, diagnoses, length of stay, and discharge outcomes.

Data is not tracked in this repository. See the setup instructions below
for how to obtain and place the data files before running any analysis.

Expected data location:
data/raw/admissions.csv

---

## Setup Instructions

Clone the repository and set up the environment:
```bash
git clone <repo-url>
cd m1-l1-git-workflows-ameer-00
```

Create and activate a virtual environment:
```bash
python -m venv .venv

# Mac / Linux
source .venv/bin/activate

# Windows Git Bash
source .venv/Scripts/activate

# Windows CMD
.venv\Scripts\activate.bat

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install dependencies and validate the environment:
```bash
pip install -r requirements.txt
python test_environment.py    # should print "Environment OK"
```
## Project Structure

m1-l1-git-workflows-ameer-00/
├── README.md             — Project overview and setup instructions
├── CHANGELOG.md          — Record of notable changes
├── AGENTS.md             — AI contribution policy
├── requirements.txt      — Python dependencies
├── setup.sh              — Automated environment setup script
├── test_environment.py   — Environment validation
├── .gitignore            — Files excluded from version control
├── src/                  — Production source code
├── notebooks/            — Exploratory analysis notebooks
├── data/                 — Data directory (contents not committed to Git)
│   └── raw/              — Original unmodified data files
└── tests/                — Automated tests

---

## Contributing

- Branch naming: `setup/`, `feature/`, `fix/`
- Open a PR to `main` for all changes
- Commit messages: imperative mood, ≤ 50 characters

---
