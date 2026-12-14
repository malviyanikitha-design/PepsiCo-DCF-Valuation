# PepsiCo (PEP) DCF Valuation

A free-cash-flow-to-firm (FCFF) discounted cash flow model for PepsiCo, built in Excel from FY2021–FY2025 annual report data.

## Result (market data as of 8 December 2026)

| Metric | Value |
|---|---|
| Enterprise value | $285.8bn |
| Equity value | $244.6bn |
| **Intrinsic value per share** | **$178.92** |
| Market price | $137.10 |
| Implied upside | 30.5% |
| WACC | 5.63% |
| Terminal growth | 2.50% |
| Terminal value share of EV | 89% |

Read the upside with the [limitations](#limitations) in mind. This is a learning project, not investment advice.

![Revenue and FCFF](images/revenue_fcff.png)

![Sensitivity](images/sensitivity.png)

## Method

1. FCFF = EBIT × (1 − tax rate) + D&A − CapEx − change in operating working capital
2. Cost of equity (CAPM) = 5.01% + 0.30 × 4.46% = 6.35%
3. After-tax cost of debt = 3.04%; weights are 78% equity and 22% debt
4. Terminal value uses the Gordon growth method
5. Equity value = enterprise value − (total debt − cash), using the 5 September 2026 balance sheet and 1,367m diluted shares
6. Valuation date is 8 December 2026: FY2026 is excluded and FY2027–FY2030 cash flows are discounted from that date

## Forecast assumptions (FY2026–FY2030)

| Driver | Assumption | Basis |
|---|---|---|
| Revenue growth | 6% in FY2026, then 4% | FY2026 matches company guidance of about 6% (8 October 2026); later years are my assumptions |
| Gross margin | 53.9% | FY2021–FY2025 average |
| Operating margin | 13.1% | Analyst assumption |
| Tax rate | 19.25% | FY2021–FY2025 average |
| D&A / revenue | 3.40% | FY2021–FY2025 average |
| CapEx / revenue | 4.9% in FY2026, then 5.67% | FY2026 follows guidance (below 5%); later years use the FY2021–FY2025 average |
| Change in NWC | 0 | Neutral case |

## Workbook guide

| Sheet(s) | Contents |
|---|---|
| Executive Summary | Headline valuation and sensitivity |
| Read Me, Source Register | Conventions and filing sources |
| Historical P&L, BS, Cash Flow | Reported statements |
| Checks | Live integrity tests (all should show PASS) |
| Analysis sheets, Historical FCFF | Margins, cash flow, working capital |
| Forecast Assumptions, Revenue Forecast | Projections |
| DCF Valuation | WACC, terminal value, sensitivity |

Open `model/PepsiCo_DCF.xlsx` in Excel or LibreOffice. Change the drivers on **Forecast Assumptions**, or the market inputs on **DCF Valuation**. The charts above are static images and do not update.

## Limitations

- **Timing.** Cash flow between 5 September 2026 (latest balance sheet) and the end of FY2026 is not counted.
- **Terminal value** is 89% of enterprise value, and the low WACC makes the result very sensitive.
- **CapEx.** Returning to 5.67% from FY2027 assumes spending rises again after FY2026.
- **Equity bridge** ignores short-term investments, noncontrolling interests, affiliate investments, leases and pensions.

## Sources

PepsiCo Form 10-K filings for FY2021, FY2023 and FY2025 (see the Source Register sheet) and Q3 2026 results (Form 8-K, 8 October 2026). Review changes are listed in [docs/REVIEW_NOTES.md](docs/REVIEW_NOTES.md).
