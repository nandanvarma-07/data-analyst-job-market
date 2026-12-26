# Data Analyst Job Market Analysis (2023)

What does the data analyst job market actually ask for? I analysed **785,741 real data job postings** from 2023 to find the most in-demand skills, the skills that pay best, how data analyst salaries compare with other data roles, and how much AI skills are showing up.

![Power BI dashboard](images/dashboard.png)

## Key findings

| Question | Answer |
|---|---|
| Most in-demand skill | **SQL**, in 47% of data analyst postings, then Excel (34%) and Python (29%) |
| Best mix of demand and pay | **Python**: in 29% of postings, with the highest median salary of the top 10 skills ($98,500) |
| Highest-paying skills | Cloud and big data tools: **Spark ($111k), Snowflake ($110k), Databricks ($110k)** |
| Data analyst median salary | **$90,000**, against $127,500 for Data Scientist and $111,175 for Senior Data Analyst |
| Remote jobs | Only **6.8%** of data analyst postings are fully remote |
| AI/ML skills | Asked for in **0.8%** of data analyst postings, rising from about 0.6% to 1.1% during 2023, against 16% of Data Scientist postings |

**Takeaway:** SQL, Excel, Python, Tableau and Power BI are what data analyst jobs ask for today. Cloud tools and AI/ML skills are the way to stand out and move into higher-paid roles.

## Charts

| | |
|---|---|
| ![Top skills](images/top_skills.png) | ![Demand vs pay](images/demand_vs_pay.png) |
| ![Salary by role](images/salary_by_role.png) | ![Top paying skills](images/top_paying_skills.png) |
| ![AI trend](images/ai_trend.png) | ![AI skills by role](images/ai_by_role.png) |

## Process

| Step | Notebook / file | What it does |
|---|---|---|
| 1. Explore | [`01_explore_data.ipynb`](01_explore_data.ipynb) | Load the data, check its size, columns and missing values |
| 2. Clean | [`02_clean_data.ipynb`](02_clean_data.ipynb) | Remove duplicates, fix dates, correct mislabelled countries, keep Data Analyst jobs, turn skills into a one-row-per-skill table |
| 3. Analyse | [`03_analysis.ipynb`](03_analysis.ipynb) | Top skills, top-paying skills, demand vs pay, salary by role, top countries |
| 4. AI angle | [`04_ai_skills.ipynb`](04_ai_skills.ipynb) | Share of postings asking for AI/ML skills, monthly trend, comparison across roles |
| 5. Dashboard | [`dashboard/job_market_dashboard.pbix`](dashboard/job_market_dashboard.pbix) | Interactive Power BI dashboard with KPI cards, charts and country/remote filters |

### Data quality issues I found and fixed
- **Mislabelled countries:** about 22,000 postings were labelled "Sudan" but were actually US jobs (Washington DC, Austin TX, ...) or remote "Anywhere" jobs. I relabelled them as United States or Unknown.
- **Missing salaries:** only about 3% of data analyst postings list a yearly salary. I kept every row and used the salaried rows only for salary questions, so skill findings use the full data.
- **Duplicates:** removed 101 exact duplicate rows.
- **Types in Power BI:** the salary column loaded as text, so I added a numeric salary column and checked every DAX measure against the Python results.

## Tools
- **Python:** pandas, matplotlib, Jupyter
- **Power BI:** data model with a one-to-many relationship, DAX measures, Top N filters, slicers
- **Git and GitHub** for version control

## Data
[data_jobs](https://huggingface.co/datasets/lukebarousse/data_jobs) by Luke Barousse on Hugging Face (Apache-2.0): about 786,000 data job postings from 2023.

## How to run it
1. Clone this repository.
2. Download `data_jobs.csv` from the link above into a `data/` folder.
3. Create a virtual environment and install the packages:
   ```
   python -m venv .venv
   .venv\Scripts\python -m pip install pandas matplotlib ipykernel
   ```
4. Run the notebooks in order (01 to 04). Notebook 02 creates the clean files the dashboard uses.

## Limitations
- The data covers 2023 only, when tools like ChatGPT were brand new, so AI demand is likely higher today.
- AI/ML demand is measured from named skills, not full job descriptions.
- Salary results rest on about 5,450 salaried data analyst postings, mostly in the US, so they describe the US market best.

## Author
**Laxmi Nandan Varma Dandu**, M.S. Computer and Information Science, Saint Louis University
[LinkedIn](https://www.linkedin.com/in/nandan-varma-255674274/)
