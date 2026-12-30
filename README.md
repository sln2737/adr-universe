# The wealth of the 2024 Lok Sabha

An interactive page on the assets declared by the 543 Members of Parliament (MPs) elected to the 18th Lok Sabha in 2024. It covers how concentrated the declared wealth is, how it splits by party, and how fast each MP's declared assets grew from their first election affidavit on record.

Open `index.html` through a web server (for example GitHub Pages, or `python3 -m http.server` in this folder). Opening the file directly from disk will not load the data files.

## Sources

- **2024 assets:** Association for Democratic Reforms (ADR), *Lok Sabha Elections 2024: Analysis of Criminal Background, Financial, Education, Gender and other details of Winners*, Table 4-25 "Full Asset Details of MPs", printed pages 416–437 (PDF pages 421–442). https://adrindia.org/sites/default/files/Lok_Sabha_2024_Book_0.pdf
- **Candidate figures:** the same book, Table 1-2 (page 21) and the summary on page 23.
- **First affidavits:** ADR's MyNeta database (https://myneta.info), read in December 2026.
- **Inflation:** Cost Inflation Index (CII), Income Tax Department, Notification 70/2025 (2001-02 = 100, 2024-25 = 363).
- **Market:** Nifty 50 Total Return Index, 14.2% a year from 30 June 1999 to 15 December 2021. NSE Indices, "25 Years Journey of Nifty50", page 3.

## Data files (`data/`)

| File | Contents |
|---|---|
| `mp_assets.tsv` | All 543 seats from ADR Table 4-25: movable, immovable and total assets in rupees, with the printed page number for each row. |
| `book_facts.tsv` | Candidate-level figures from the book, with page numbers. |
| `first_entries.tsv` | Each MP's earliest election affidavit found on MyNeta: year, label, declared total, how it was matched, and a flag for entries at the start of MyNeta's records. |
| `benchmarks.tsv` | CII values by financial year and the market rate, with sources. |
| `mp_wealth_growth.csv` | The page's own calculation per seat: growth multiple, compound annual growth rate (CAGR), inflation rate over the same years, and band. |

## Method

- **First entry.** Found two ways: MyNeta's own "Other Elections" links between a person's affidavits, and a MyNeta name search for every MP whose first entry was 2024 or 2014 onwards (371 MPs). A search hit counts only if the father's or spouse's name matches and the declared ages fit the years between the affidavits (within 2 years), or if MyNeta itself links the two. Hits that fail the age test are listed under `possible_earlier` but not used. Ministers' asset statements, Rajya Sabha records, local-body elections, entries without a year and entries belonging to a namesake or relative are excluded.
- **Growth.** CAGR = (2024 total ÷ first total)^(1 ÷ years) − 1.
- **Bands.**
  - Declined: below 0%.
  - Below inflation: below the CII inflation rate for the same years.
  - Inflation to market: from inflation up to 14.2% a year.
  - Above market: 14.2% to 28.4% a year.
  - Far above market: 28.4% a year or more (twice the market rate).
  - First entries from 2020 to 2023 are shown as "Window under 5 years" and not banded. MPs with no earlier affidavit are shown as "First affidavit in 2024".

## Caveats

- Values are self-declared in nomination affidavits. They are not audited or market-valued, and they are gross assets of the candidate, spouse and dependants, before liabilities.
- Growth faster than the benchmarks can have lawful explanations, such as inheritance, business or professional income, marriage, revaluation of property, or family assets being included. The bands describe a rate of change only.
- MyNeta's records mostly start between 2003 and 2008. Entries from 2006 or earlier are flagged: those MPs may have contested before.
- MyNeta's search returns at most about 50 results, so an older entry for a very common name may be missing. A few MPs known to have contested earlier (Balram Naik, K Subbarayan, R K Chaudhary, Aga Ruhullah Mehdi) have no earlier affidavit found.
- One long-run market rate is used for every span; it is not matched to each MP's years. The CII is an income-tax index, not the Consumer Price Index (CPI).
- Rahul Gandhi won two seats and appears twice in ADR's table, so the 543-seat total counts his assets twice.
