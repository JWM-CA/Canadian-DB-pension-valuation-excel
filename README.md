# Defined Benefit (DB) Pension Valuation Model (Excel)

A transparent, dynamic Excel valuation model estimating the Defined Benefit Obligation (DBO) of a hypothetical 200-member Canadian final-salary DB pension plan using the **Projected Unit Credit (PUC)** method and **CPM2014** mortality rates.

<img width="1141" height="522" alt="image" src="https://github.com/user-attachments/assets/4ac5c371-bd5a-438c-9626-cce66d7007f0" />
<img width="1153" height="332" alt="image" src="https://github.com/user-attachments/assets/90ae7659-19dd-4b3d-ade4-7b47a2496fbc" />

## Key Results

| Metric | Value (CAD) | Notes |
| --- | ---: | --- |
| **Total DBO (Base, 4.90%)** | **$43,149,824** | $215,749 per member across 200 members |
| Active (140 / 70%) | $28,670,660 | 66.4% of DBO (avg. age 43.1) |
| Deferred (30 / 15%) | $6,553,600 | 15.2% of DBO (avg. age 50.6) |
| Retired (30 / 15%) | $7,925,564 | 18.4% of DBO (avg. age 77.6) |
| **Discount Rate −50 bps (4.40%)** | **$47,583,528** | **+$4,433,703 (+10.28%)** |
| **Discount Rate +50 bps (5.40%)** | **$39,296,307** | **−$3,853,517 (−8.93%)** |
| **Implied Effective Duration** | **~19.2 years** | Driven by high active share (70%) and young average age (49.4) |

Because 70% of the census consists of active members with a relatively young average age (49.4), cash flows are weighted further into the future, resulting in a long effective duration (~19.2 years) and pronounced sensitivity to discount rate shifts.

## Plan Design & Valuation Assumptions

- **Benefit Formula:** 2.00% × projected final salary × years of service to date (active members); fixed accrued pensions for deferred and retired members
- **Normal Retirement Age (NRA):** 65
- **Salary Escalation:** 3.00% per annum to NRA
- **Discount Rate:** 4.90% base rate with ±50 bps parallel sensitivity shifts (4.40% / 5.40%)
- **Mortality Table:** Static CPM2014 Composite (Male & Female, ages 18–115; CIA / SOA Tables 2790 & 2791)
- **Payment Timing:** Annual annuity-due (payable in advance at the start of each year)

## Workbook Structure

1. **`Summary`** — Centralized assumption inputs, DBO breakdown by member status, ±50 bps discount rate sensitivity table and chart, and a single-member walkthrough (`A001`) for step-by-step auditability.
2. **`Members`** — Individual valuation engine for 200 simulated members (including edge-case test profiles at the top: `A001` 1 year from NRA, `A002` 0 years of service, `D001` deferred 1 year from NRA, `R001` retired).
3. **`Mortality`** — Age- and sex-specific life table calculating immediate and deferred life annuity-due factors via **backward recursion** from age 115 across all three discount rate scenarios:
   $$a_x = G_x + \frac{p_x \cdot a_{x+1}}{1 + i}$$
   where $G_x = 1$ for $x \ge \text{NRA}$ and $0$ otherwise.

*Individual benefit projection and DBO lookup using Named Ranges (`PVTable`, `BaseDBO`, `MemberStatus`) for clean formula auditability.*

<img width="1266" height="521" alt="image" src="https://github.com/user-attachments/assets/ddc02479-3f8d-469b-967e-1c14a486e085" />
<img width="919" height="537" alt="image" src="https://github.com/user-attachments/assets/90a92bcd-a92b-420a-9f40-abf8a6b03823" />
*CPM2014 backward recursion around age 65 showing the transition from deferred to immediate annuity-due factors.*

## Modeling Simplifications & Real-World Extensions

To keep the workbook transparent and self-contained, several practical simplifications were made. In a full Canadian actuarial consulting valuation (e.g., IAS 19 / CPA Canada Section 3462 or funding valuation), the model would be extended to include:

- **Generational Mortality Improvement:** Applying scale **CPM-B** rather than static CPM2014 rates to reflect future longevity trends.
- **Current Service Cost (CSC):** Measuring the additional 1-year benefit accrual for active members alongside the DBO.
- **Monthly Payment Adjustment:** Converting annual annuity-due factors to monthly payments (e.g., via Woolhouse's formula or exact monthly cash flows).
- **Pre-Retirement Decrements & Ancillary Benefits:** Incorporating turnover/withdrawal rates, early retirement subsidies, disability, and joint-and-survivor spouse benefits.

## Data Sources

- Canadian Institute of Actuaries (CIA) — *Canadian Pensioners' Mortality (CPM2014)*
- Society of Actuaries (SOA) Mortality Tables — [Table 2790 (CPM2014 Male)](https://mort.soa.org/ViewTable.aspx?TableIdentity=2790) & [Table 2791 (CPM2014 Female)](https://mort.soa.org/ViewTable.aspx?TableIdentity=2791)
