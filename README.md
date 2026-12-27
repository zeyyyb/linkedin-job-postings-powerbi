[README (4).md](https://github.com/user-attachments/files/36896323/README.4.md)
# LinkedIn Job Postings Dashboard (Power BI)

An interactive Power BI dashboard built on the LinkedIn Job Postings dataset (2023, ~15,900 postings). It is the first part of a data project: exploring the job market with Power BI now, and with SQL (PostgreSQL) next.

![Dashboard screenshot](dashboard.png)

## What the dashboard shows

- **Total postings:** 15,886
- **Postings by work type:** full-time postings dominate (about 12,800), followed by contract (about 1,700) and part-time (about 1,000).
- **Postings by experience level:** mid-senior and entry-level roles lead; a large share of postings has no experience level listed.
- **Top 10 hiring companies:** City Lifestyle (161), Verizon (113), Insight Global (108), Amazon (93), Google (93), The Mom Project (92), Vivian Health (71), Booz Allen Hamilton (70), 7-Eleven (68), Robert Half (56).

## Data

- Source: LinkedIn Job Postings 2023 dataset from Kaggle.
- Tables used: `job_postings` and `companies`, merged into one table on `company_id` before loading.
- Preparation: removed the long `description` column, converted decimal IDs and timestamps to integers, and added company name, size, country, state and city to each posting.

## Notes and limitations

- Some postings have no company name, so they appear as a blank bar in the top-companies chart.
- Salaries were rounded to whole numbers. Salary periods (hourly, monthly, yearly) are mixed, so they need to be split by `pay_period` before any comparison.
- The CSV files use `.0` decimals, which Power BI with a Turkish regional setting reads incorrectly. If you open the raw files, set the import locale to English (United States).

## Files

- `linkedin-is-ilanlari-dashboard.pbix`: Power BI report (open with Power BI Desktop)
- `dashboard.png`: dashboard screenshot

## Next steps

- Load the data into PostgreSQL and answer the same questions with SQL (JOIN, GROUP BY).
- Add a salary and remote-work page to the dashboard.

## Tools

Power BI Desktop, Power Query, Python (data cleaning).
