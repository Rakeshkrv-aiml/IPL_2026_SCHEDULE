# IPL 2026 Schedule Generator (AI + Constraints Project)

## 1. Project Overview

This project aims to generate a **complete IPL 2026 match schedule** using
data science and optimization techniques.

Instead of manually designing the fixtures, we will:
- Define **100+ realistic constraints** (fairness, travel, gaps, venues, etc.)
- Use Python to **model the problem** as a constraint/optimization problem
- Automatically generate one or more **valid schedules**
- Compare different schedule variants based on objective functions
  (fairness, rest days, TV slots, etc.)

This is my **first end-to-end project** in my new VS Code + Git + GitHub setup.

---

## 2. Goals

- Practice **end-to-end data science project structure**
- Use **Python** for:
  - Data handling (pandas)
  - Scheduling / optimization
  - Simulations & analysis
- Use **Git + GitHub** to manage versions and share the work publicly
- Create a project that is:
  - Technically solid
  - Fun and unique
  - Good to showcase in interviews

---

## 3. High-Level Approach (Planned)

1. **Define the entities**
   - Teams, venues, slots, phases (league, playoffs), etc.

2. **List constraints**
   - Home/away balance
   - Minimum rest days between matches
   - Max travel load
   - TV slot rules
   - Double headers restrictions
   - And many more…

3. **Model the problem**
   - Represent the schedule as a set of decision variables
   - Encode constraints in code
   - Use search/optimization to generate valid fixtures

4. **Evaluate schedules**
   - Compute fairness metrics
   - Identify bottlenecks (e.g., too many away games in a row)

5. **Export & visualize**
   - Final schedule as CSV/Excel
   - Simple plots and summary tables

---

## 4. Repository Structure

```text
IPL_2026_SCHEDULE/
├── data/
│   ├── raw/          # Input data (teams, venues, etc.)
│   └── processed/    # Cleaned/derived data
├── notebooks/        # Jupyter notebooks for EDA and experiments
├── src/
│   └── ipl_scheduler/
│       ├── __init__.py
│       └── main.py   # Entry point for running the scheduler
├── configs/          # Configuration files (YAML/JSON) – later
├── experiments/      # Experiment logs and notes – later
├── reports/          # Generated outputs (figures, tables, etc.)
├── requirements.txt  # Python dependencies
├── .gitignore
└── README.md
