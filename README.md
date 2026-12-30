# Bank Loan Performance Analysis: A PACE Report

**Author:** Tobenna Okeke · [LinkedIn](https://linkedin.com/in/tobenna-okeke) · [GitHub](https://github.com/tobezhanabi)
**Tools:** SQL Server (SSMS) · Tableau · Excel
**Dataset:** 38,576 consumer loan applications issued January to December 2021
**Framework:** Google's PACE workflow (Plan, Analyze, Construct, Execute)

---

## Executive summary

The loan book grew strongly through 2021 and is profitable overall, but a minority of loans carries a disproportionate share of the losses.

| Headline metric | Value |
|---|---:|
| Loan applications | **38,576** |
| Total funded amount | **$435.76M** |
| Total amount received | **$473.07M** (108.6% of funded) |
| Average interest rate | **12.05%** |
| Average debt-to-income ratio (DTI) | **13.33%** |
| Good loans (Fully Paid + Current) | **86.2%** of applications |
| Bad loans (Charged Off) | **13.8%** of applications |

**Key findings**

1. **Strong growth.** Monthly applications rose from 2,332 in January to 4,314 in December (+85%), and monthly funding more than doubled from $25.0M to $54.0M. December month-to-date funding was up 13.0% on November.
2. **Charge-offs are costly.** The 5,333 charged-off loans received $37.3M against $65.5M funded, a recovery of 56.9% and a shortfall of $28.2M. Good loans returned 117.7% of funded value.
3. **Term and grade are the strongest risk signals.** 60-month loans were charged off at 22.3% versus 10.7% for 36-month loans. Charge-off rates climb steadily from 5.7% for Grade A to 31.3% for Grade G.
4. **Purpose matters.** Debt consolidation is the core product (53.3% of funded value). Small business loans have the highest charge-off rate among the larger categories (25.6%) and are the only purpose where total received is below total funded (98.7%).
5. **Concentration.** Five states (CA, NY, TX, FL, NJ) account for 46.7% of funded value, with California alone at 17.9% of applications.

**Headline recommendation:** review risk-based pricing and approval criteria for 60-month loans, Grades D to G and small business loans, while continuing to grow the lower-risk 36-month, Grade A to C book.

---

## 1. PLAN

### 1.1 Business context

A retail lender needs a consistent, self-service view of how its loan portfolio is performing: how much it lends, how much it collects, and where credit risk is concentrated. Leadership and the credit-risk team currently lack a single source for month-over-month (MoM) trends and good-versus-bad loan performance.

### 1.2 Stakeholders

| Stakeholder | What they need |
|---|---|
| Executive leadership | Portfolio growth, collections and headline risk at a glance |
| Credit risk and underwriting | Which borrower and loan segments produce charge-offs |
| Finance | Funded versus received cash, and interest-rate trends |
| Marketing and product | Where demand is concentrated (state, purpose, borrower profile) |

### 1.3 Objectives and business questions

1. How large is the loan book, and how fast is it growing month over month?
2. How much of the funded amount is being recovered, and how does that differ for good and bad loans?
3. Which loan terms, grades, purposes and borrower characteristics are associated with charge-offs?
4. Where (geographically and by segment) is lending concentrated?

### 1.4 Key performance indicators

| KPI | Definition |
|---|---|
| Total Loan Applications | Count of loan IDs |
| Total Funded Amount | Sum of `loan_amount` |
| Total Amount Received | Sum of `total_payment` |
| Average Interest Rate | Mean of `int_rate` |
| Average DTI | Mean of `dti` |
| MTD / PMTD | Metric for the latest month in the data / the month before |
| MoM change | (MTD − PMTD) ÷ PMTD |
| Good loan | `loan_status` is *Fully Paid* or *Current* |
| Bad loan | `loan_status` is *Charged Off* |

### 1.5 Approach and deliverables

| Phase | Tool | Output |
|---|---|---|
| Clean and prepare | SQL Server (SSMS) | `financial_loan_raw` table with typed dates |
| Analyze and aggregate | SQL | KPI, MTD/PMTD/MoM and segment queries |
| Visualize | Tableau | Three dashboards: Summary, Overview, Details |
| Communicate | Markdown report and slide deck | This document and the presentation |

---

## 2. ANALYZE

### 2.1 Data overview

One table, `financial_loan_raw`, with 38,576 rows and 24 columns, one row per loan. Key fields:

| Group | Columns |
|---|---|
| Identifiers | `id`, `member_id` |
| Loan terms | `loan_amount`, `term`, `int_rate`, `installment`, `grade`, `sub_grade`, `purpose`, `application_type` |
| Borrower profile | `annual_income`, `dti`, `emp_length`, `emp_title`, `home_ownership`, `verification_status`, `address_state`, `total_acc` |
| Performance | `loan_status`, `total_payment` |
| Dates | `issue_date`, `last_payment_date`, `next_payment_date`, `last_credit_pull_date` |

### 2.2 Data preparation and quality checks

| Check | Result | Action |
|---|---|---|
| Row count | 38,576 as expected | None |
| Duplicate `id` values | 0 | None |
| Date columns stored as text in mixed formats (`DD/MM/YYYY`, `DD-MM-YYYY`, `YYYY-MM-DD`) | Four columns affected | Converted with `TRY_CONVERT` and a `CASE` on the pattern; originals dropped and new columns renamed |
| Missing values | Only `emp_title` (1,438 nulls); not used in KPIs | Left as is |
| Date coverage | 1 Jan 2021 to 12 Dec 2021 | December treated as month-to-date |

### 2.3 Portfolio performance

**Month-over-month (December 2021 vs November 2021)**

| KPI | December (MTD) | November (PMTD) | MoM change |
|---|---:|---:|---:|
| Loan applications | 4,314 | 4,035 | +6.9% |
| Funded amount | $53.98M | $47.75M | +13.0% |
| Amount received | $58.07M | $50.13M | +15.8% |
| Average interest rate | 12.36% | 11.94% | +3.5% |
| Average DTI | 13.67% | 13.30% | +2.7% |

**Monthly trend**

| Month | Applications | Funded ($M) | Received ($M) |
|---|---:|---:|---:|
| Jan 2021 | 2,332 | 25.03 | 27.58 |
| Feb 2021 | 2,279 | 24.65 | 27.72 |
| Mar 2021 | 2,627 | 28.88 | 32.26 |
| Apr 2021 | 2,755 | 29.80 | 32.50 |
| May 2021 | 2,911 | 31.74 | 33.75 |
| Jun 2021 | 3,184 | 34.16 | 36.16 |
| Jul 2021 | 3,366 | 35.81 | 38.83 |
| Aug 2021 | 3,441 | 38.15 | 42.68 |
| Sep 2021 | 3,536 | 40.91 | 43.98 |
| Oct 2021 | 3,796 | 44.89 | 49.40 |
| Nov 2021 | 4,035 | 47.75 | 50.13 |
| Dec 2021 | 4,314 | 53.98 | 58.07 |

![Monthly funded vs received](/monthly_trend.png)

### 2.4 Good versus bad loans

| | Good loans | Bad loans |
|---|---:|---:|
| Applications | 33,243 (86.2%) | 5,333 (13.8%) |
| Funded amount | $370.22M | $65.53M |
| Amount received | $435.79M | $37.28M |
| Received / funded | 117.7% | 56.9% |
| Average interest rate | 11.76% | 13.88% |
| Average DTI | 13.22% | 14.00% |

![Good vs bad](/good_vs_bad.png)

By status: Fully Paid 32,145 loans, Current 1,098, Charged Off 5,333. Charged-off loans carry higher average interest rates and DTI than fully paid loans (13.88% vs 11.64%, and 14.00% vs 13.17%), which is consistent with risk-based pricing but also shows that higher rates did not compensate for the losses in this period.

### 2.5 Segment analysis

**Loan term**

| Term | Applications | Funded ($M) | Received ($M) | Received / Funded | Charge-off rate | Avg. interest rate |
|---|---:|---:|---:|---:|---:|---:|
|  36 months | 28,237 | 273.0 | 294.7 | 107.9% | 10.7% | 11.03% |
|  60 months | 10,339 | 162.7 | 178.4 | 109.6% | 22.3% | 14.83% |

![Term risk](/term_risk.png)

**Credit grade**

| Grade | Applications | Funded ($M) | Received ($M) | Received / Funded | Charge-off rate | Avg. interest rate |
|---|---:|---:|---:|---:|---:|---:|
| A | 9,689 | 84.3 | 88.1 | 104.5% | 5.7% | 7.35% |
| B | 11,674 | 130.7 | 140.8 | 107.7% | 11.5% | 11.03% |
| C | 7,904 | 87.5 | 96.0 | 109.7% | 16.0% | 13.55% |
| D | 5,182 | 63.9 | 70.8 | 110.8% | 20.7% | 15.71% |
| E | 2,786 | 44.2 | 49.2 | 111.3% | 24.8% | 17.71% |
| F | 1,028 | 18.9 | 21.0 | 111.1% | 30.3% | 19.74% |
| G | 313 | 6.3 | 7.3 | 114.5% | 31.3% | 21.40% |

![Grade risk](/grade_risk.png)

**Loan purpose**

| Purpose | Applications | Funded ($M) | Received ($M) | Received / Funded | Charge-off rate | Avg. interest rate |
|---|---:|---:|---:|---:|---:|---:|
| Debt consolidation | 18,214 | 232.5 | 253.8 | 109.2% | 14.6% | 12.50% |
| credit card | 4,998 | 58.9 | 65.2 | 110.7% | 10.2% | 11.73% |
| home improvement | 2,876 | 33.4 | 36.4 | 109.1% | 11.4% | 11.40% |
| other | 3,824 | 31.2 | 33.3 | 106.8% | 15.4% | 11.86% |
| small business | 1,776 | 24.1 | 23.8 | 98.7% | 25.6% | 13.03% |
| major purchase | 2,110 | 17.3 | 18.7 | 108.3% | 9.8% | 10.87% |
| car | 1,497 | 10.2 | 11.3 | 110.8% | 10.4% | 10.59% |
| wedding | 928 | 9.2 | 10.3 | 111.3% | 9.3% | 11.89% |
| medical | 667 | 5.5 | 5.9 | 105.7% | 15.0% | 11.57% |
| house | 366 | 4.8 | 5.2 | 107.5% | 15.6% | 12.38% |
| moving | 559 | 3.7 | 4.0 | 106.7% | 15.0% | 11.59% |
| educational | 315 | 2.2 | 2.2 | 104.0% | 15.9% | 11.65% |
| vacation | 352 | 2.0 | 2.1 | 107.6% | 14.2% | 10.88% |
| renewable_energy | 94 | 0.8 | 0.9 | 106.3% | 18.1% | 11.50% |

![Purpose](/purpose.png)

**Home ownership**

| Home ownership | Applications | Funded ($M) | Received ($M) | Received / Funded | Charge-off rate | Avg. interest rate |
|---|---:|---:|---:|---:|---:|---:|
| MORTGAGE | 17,198 | 219.3 | 238.5 | 108.7% | 13.0% | 11.80% |
| RENT | 18,439 | 185.8 | 201.8 | 108.6% | 14.6% | 12.30% |
| OWN | 2,838 | 29.6 | 31.7 | 107.2% | 14.0% | 11.89% |
| OTHER | 98 | 1.0 | 1.0 | 98.1% | 18.4% | 12.04% |
| NONE | 3 | 0.0 | 0.0 | 113.4% | 0.0% | 8.70% |

**Verification status**

| Verification status | Applications | Funded ($M) | Received ($M) | Received / Funded | Charge-off rate | Avg. interest rate |
|---|---:|---:|---:|---:|---:|---:|
| Verified | 12,335 | 197.0 | 214.6 | 109.0% | 15.7% | 13.09% |
| Not Verified | 16,464 | 139.7 | 150.9 | 108.0% | 12.2% | 11.23% |
| Source Verified | 9,777 | 99.1 | 107.6 | 108.5% | 14.1% | 12.12% |

**Employment length**

| Employment length | Applications | Funded ($M) | Received ($M) | Received / Funded | Charge-off rate | Avg. interest rate |
|---|---:|---:|---:|---:|---:|---:|
| < 1 year | 4,575 | 44.2 | 47.5 | 107.5% | 13.8% | 11.92% |
| 1 year | 3,229 | 32.9 | 35.5 | 108.0% | 13.8% | 12.05% |
| 2 years | 4,382 | 45.0 | 49.2 | 109.4% | 12.8% | 12.07% |
| 3 years | 4,088 | 43.9 | 47.6 | 108.2% | 13.4% | 12.02% |
| 4 years | 3,428 | 37.6 | 41.0 | 108.9% | 13.2% | 12.17% |
| 5 years | 3,273 | 37.0 | 40.4 | 109.3% | 13.7% | 12.03% |
| 6 years | 2,228 | 25.6 | 27.9 | 109.0% | 13.7% | 12.07% |
| 7 years | 1,772 | 20.8 | 22.6 | 108.5% | 14.8% | 12.18% |
| 8 years | 1,476 | 17.6 | 19.0 | 108.4% | 13.6% | 11.91% |
| 9 years | 1,255 | 15.1 | 16.5 | 109.5% | 12.4% | 11.91% |
| 10+ years | 8,870 | 116.1 | 125.9 | 108.4% | 14.9% | 12.09% |

**Top 10 states by funded amount**

| State | Applications | Funded ($M) | Received ($M) | Received / Funded | Charge-off rate | Avg. interest rate |
|---|---:|---:|---:|---:|---:|---:|
| CA | 6,894 | 78.5 | 83.9 | 106.9% | 15.3% | 12.15% |
| NY | 3,701 | 42.1 | 46.1 | 109.6% | 12.6% | 12.11% |
| TX | 2,664 | 31.2 | 34.4 | 110.1% | 11.3% | 12.05% |
| FL | 2,773 | 30.0 | 31.6 | 105.2% | 17.3% | 11.98% |
| NJ | 1,822 | 21.7 | 23.4 | 108.2% | 15.0% | 12.24% |
| IL | 1,486 | 17.1 | 18.9 | 110.2% | 12.9% | 12.05% |
| VA | 1,375 | 16.0 | 17.7 | 110.8% | 12.4% | 12.22% |
| PA | 1,482 | 15.8 | 17.5 | 110.3% | 11.4% | 11.69% |
| GA | 1,355 | 15.5 | 16.7 | 108.1% | 15.3% | 11.96% |
| MA | 1,310 | 15.1 | 16.7 | 110.8% | 11.5% | 11.87% |

![Top states](/top_states.png)

### 2.6 Insights

- **Growth is broad and steady.** Applications and funding rose in every month of 2021.
- **Recovery gap on bad loans.** Charge-offs recover roughly 57 cents per dollar funded, while good loans return about $1.18 per dollar. Each percentage point of charge-off rate therefore matters materially.
- **Risk rises sharply with term and grade.** Grades D to G represent 30.6% of funded value but have charge-off rates of 20.7% to 31.3%. Grade A has a 5.7% rate.
- **Small business is the weak spot.** At 25.6%, its charge-off rate is more than double the portfolio average of 13.8%, and total received is only 98.7% of funded.
- **Employment length is a weak signal.** Charge-off rates sit in a narrow 12% to 15% band, with the 10+ year group the highest (14.9%).
- **Verified income did not mean lower risk.** Verified borrowers were charged off more often (15.7%) than unverified ones (12.2%). A plausible explanation is selection (riskier applications are more likely to be verified), but this data cannot confirm it.
- **Renters carry more risk than mortgage holders** (14.6% vs 13.0%).

---

## 3. CONSTRUCT

### 3.1 SQL layer (SQL Server)

**Step 1: Fix data types.** Text dates in three formats were converted to `DATE`:

```sql
ALTER TABLE bankloan.dbo.financial_loan_raw ADD con_issue_date DATE;

UPDATE bankloan.dbo.financial_loan_raw
SET con_issue_date =
    CASE
        WHEN issue_date LIKE '__/__/____' THEN TRY_CONVERT(DATE, issue_date, 103)
        WHEN issue_date LIKE '__-__-____' THEN TRY_CONVERT(DATE, issue_date, 105)
        WHEN issue_date LIKE '____-__-__' THEN TRY_CONVERT(DATE, issue_date, 23)
        ELSE NULL
    END;

ALTER TABLE bankloan.dbo.financial_loan_raw DROP COLUMN issue_date;
EXEC sp_rename 'dbo.financial_loan_raw.con_issue_date', 'issue_date', 'COLUMN';
```

The same pattern was applied to `last_credit_pull_date`, `next_payment_date` and `last_payment_date`.

**Step 2: MTD, PMTD and MoM with CTEs.**

```sql
WITH MTD_app AS (
    SELECT COUNT(id) AS MTD_Total_Loan_application
    FROM bankloan.dbo.financial_loan_raw
    WHERE MONTH(issue_date) = 12 AND YEAR(issue_date) = 2021),
PMTD_app AS (
    SELECT COUNT(id) AS PMTD_Total_Loan_application
    FROM bankloan.dbo.financial_loan_raw
    WHERE MONTH(issue_date) = 11 AND YEAR(issue_date) = 2021)
SELECT (MTD.MTD_Total_Loan_application - PMTD.PMTD_Total_Loan_application) * 100.00
       / PMTD.PMTD_Total_Loan_application AS MOM_Total_loan_application
FROM MTD_app MTD, PMTD_app PMTD;
```

The same structure produces MoM for funded amount, amount received, average interest rate and DTI.

**Step 3: Good versus bad loan metrics.**

```sql
SELECT (COUNT(CASE WHEN loan_status IN ('Fully Paid','Current') THEN id END) * 100.0)
       / COUNT(id) AS Good_loan_percentage
FROM bankloan.dbo.financial_loan_raw;
```

**Step 4: Loan status and segment summaries.**

```sql
SELECT loan_status,
       COUNT(id)              AS Loan_Count,
       SUM(total_payment)     AS Total_Amount_Received,
       SUM(loan_amount)       AS Total_Funded_Amount,
       AVG(int_rate * 100)    AS Interest_Rate,
       AVG(dti * 100)         AS DTI
FROM bankloan.dbo.financial_loan_raw
GROUP BY loan_status;
```

Equivalent `GROUP BY` queries cover month, state, term, employment length, purpose and home ownership.

### 3.2 Tableau layer

Three dashboards were built on the same dataset:

| Dashboard | Purpose | Main visuals |
|---|---|---|
| **Summary** | Portfolio KPIs and loan quality | KPI cards (total, MTD, MoM), Good vs Bad loan pies and cards, loan status table |
| **Overview** | Trends and segments | Monthly trend (area/line), state map, term pie, employment length, purpose, home ownership; a *Select Measure* parameter switches the charts between applications, funded amount and amount received |
| **Details** | Drill-down | Detailed table by purpose with measure names |

Technical notes:

- MTD and PMTD are calculated dynamically with `DATEDIFF('month', [issue_date], {MAX([issue_date])})` equal to 0 or 1, so the dashboard rolls forward automatically as new data arrives.
- MoM calculated fields use the form `(MTD − PMTD) / PMTD`, the same definition as the SQL CTEs, and each field references the correct MTD and PMTD measures.
- A `Good vs Bad Loan` calculated field groups statuses to drive the Summary page.
- KPI definitions in Tableau mirror the SQL logic (count of IDs, sum of `loan_amount`, sum of `total_payment`, and the same good/bad status grouping), so both layers answer the same questions.

### 3.3 Validation

| Metric | SQL result | Independent check (Python on the Excel extract) |
|---|---:|---:|
| Total applications | 38,576 | 38,576 |
| Total funded | 435,757,075 | 435,757,075 |
| Total received | 473,070,933 | 473,070,933 |
| December applications | 4,314 | 4,314 |
| December funded | 53,981,425 | 53,981,425 |

---

## 4. EXECUTE

### 4.1 Recommendations

1. **Review pricing and approval rules for 60-month loans.** They are 26.8% of applications but 37.3% of funded value, with double the charge-off rate of 36-month loans. Consider tighter approval thresholds, lower maximum amounts or higher pricing for long-term loans in weaker grades.
2. **Tighten Grade D to G underwriting.** These grades make up nearly a third of funded value with charge-off rates above 20%. Test stricter DTI limits and lower exposure caps for these grades.
3. **Re-underwrite small business lending.** With a 25.6% charge-off rate and received below funded, this segment needs stronger documentation, collateral or pricing before further growth.
4. **Protect the core.** Debt consolidation (53.3% of funded value) and credit card refinancing perform adequately (14.6% and 10.2% charge-off rates). Marketing spend can focus on Grade A to C, 36-month applicants.
5. **Monitor geographic concentration.** Five states hold 46.7% of funded value; add state-level charge-off tracking to the Overview dashboard.
6. **Add vintage and cohort tracking.** Compare charge-off rates by issue month to see whether the fast growth in H2 2021 is changing credit quality.

### 4.2 Limitations

- **Single year of data, with December partial.** The latest issue date is 12 December 2021, so the December MTD comparison is against a full November.
- **Right-censoring.** 1,098 *Current* loans are counted as good, but may still default. Newer vintages are therefore likely to look better than they will end up. The *Received / funded* ratios also include loans still being repaid.
- **Association, not causation.** Term, grade and interest rate are correlated, so the individual effect of each cannot be separated with descriptive statistics.
- **No financial costs.** Received versus funded ignores cost of funds, servicing and collection costs, so it is not a profit measure.
- **Minor SQL note.** The first version of the Good-loan percentage query used integer division and returned 86; using `100.0` (as in the Bad-loan query) returns 86.18.

### 4.3 Next steps

- Build a logistic regression or gradient-boosted model to estimate probability of charge-off from grade, term, DTI, income and purpose, and quantify each factor while controlling for the others. Click here https://github.com/tobezhanabi/loan-default-risk-modeling
- Add a vintage-curve analysis and expected-loss estimate by segment.
- Publish the dashboards on Tableau Public and add a stored procedure for the monthly KPI refresh.

---

## Appendix: reproducing the analysis

1. Load `bankloan.xlsx` into SQL Server table `bankloan.dbo.financial_loan_raw` (about 38,576 rows).
2. Run the type-conversion script, then the KPI and segment queries.
3. Connect Tableau to the Excel file and open `finalbankloan.twb`.
