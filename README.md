# Stock Analysis Course

A hands-on, notebook-based course that takes you from **complete beginner to genuinely pro** at reading and valuing companies. The depth target is the material you'd get from working through **Damodaran** (valuation) and **Penman** (financial-statement analysis) — accruals, earnings quality, statement reformulation, residual-income valuation — but taught friendly and from the ground up, with everything coded in Python so you *do* it, not just read it.

## How this course works

1. **Browse the modules below.** Each lesson is a Jupyter notebook (`.ipynb`). Lessons not yet written are *stubs* listing exactly what they'll cover.
2. **Ask me for a lesson** (e.g. *"give me lesson 2.4"*). I write the full deep-dive notebook — concept from first principles, worked examples on real companies, and coding exercises with reveal-able solutions.
3. **I log it to `HISTORY.md`** so next time I know what you've covered and can build on it.
4. **`GOALS.md`** holds what you want from this; tell me when it changes.

Lessons are notebooks even when light on code, because they're a great format for mixing explanation, math and runnable cells. Open them in Jupyter Lab or VS Code.

### Setup (once)
```bash
pip install pandas numpy matplotlib
jupyter lab   # or open the .ipynb in VS Code
```

## Curriculum

### Module 1: Reading & Analysing Financial Statements

- **1.1 The Income Statement** — From the top line to the bottom line, margins, common-size and growth.
- **1.2 The Balance Sheet** — What a company owns and owes at a point in time; book value, debt, working capital.
- **1.3 The Cash Flow Statement** — Operating/investing/financing cash; why cash isn't profit; free cash flow.
- **1.4 How the Statements Articulate** — The three statements as one connected system.
- **1.5 Accrual Accounting from the Ground Up** — Cash vs accrual; the matching principle; what an accrual actually is.
- **1.6 Accruals & Earnings Quality** — Sloan's accrual anomaly; measuring and interpreting accruals.
- **1.7 Revenue Recognition & Quality of the Top Line** — How revenue is recognised and where it gets gamed.
- **1.8 Non-Recurring Items & Normalising Earnings** — Separating the recurring engine from one-offs and pro-forma games.
- **1.9 Reformulating the Balance Sheet** — Penman's split into operating and financial activities (NOA, NFO).
- **1.10 Reformulating the Income Statement** — Operating income after tax, tax allocation, comprehensive income.
- **1.11 Reading the 10-K: Footnotes, Segments & MD&A** — Where the real story lives beyond the face of the statements.

### Module 2: Ratio & Profitability Analysis

- **2.1 Common-Size & Trend Analysis** — Standardising statements to compare across size and time.
- **2.2 Profitability & Returns: ROE, ROA, ROIC** — The core return-on-capital measures and their nuances.
- **2.3 DuPont Decomposition** — Breaking ROE into margin, turnover and leverage.
- **2.4 Penman Decomposition: RNOA, Leverage & Spread** — Separating operating from financing drivers of ROE.
- **2.5 Liquidity & Solvency** — Short-term survival and long-term financial risk.
- **2.6 Efficiency & the Cash Conversion Cycle** — How hard the assets and working capital work.
- **2.7 Growth Analysis & Sustainable Growth** — How fast a firm can grow from its own returns.

### Module 3: Relative Valuation

- **3.1 The Logic of Multiples** — What a multiple really is and the assumptions baked in.
- **3.2 Earnings Multiples: P/E, Forward P/E, PEG** — The most-used and most-abused multiples.
- **3.3 Book Value Multiples & the P/B-ROE Link** — Pricing equity against accounting net worth.
- **3.4 Revenue & EV/Sales Multiples** — Valuing the top line when earnings are thin or negative.
- **3.5 Enterprise-Value Multiples** — Capital-structure-neutral multiples.
- **3.6 Choosing Comparables & Controlling for Differences** — Making peer comparisons fair.

### Module 4: Intrinsic Value Models

- **4.1 Time Value of Money & Discounting** — The machinery under every valuation model.
- **4.2 Risk, Return & the Cost of Equity** — Estimating the required return on equity.
- **4.3 Cost of Debt & WACC** — Blending the cost of capital.
- **4.4 Estimating Free Cash Flows: FCFF & FCFE** — Turning statements into cash to value.
- **4.5 Estimating Growth** — Where growth comes from and how to forecast it.
- **4.6 Building a DCF** — Assembling the full model.
- **4.7 Terminal Value, Scenarios & Sensitivity** — Taming the biggest, most uncertain input.
- **4.8 The Dividend Discount Model** — Valuing the cash actually paid out.
- **4.9 Residual Earnings Valuation** — Penman's accounting-based intrinsic value.
- **4.10 Abnormal Earnings Growth & Reverse Valuation** — Growth-based valuation and reverse-engineering price.

### Module 5: Quantitative & Quality Scores

- **5.1 The Piotroski F-Score** — A 9-point financial-strength checklist, coded from scratch.
- **5.2 The Altman Z-Score** — Bankruptcy-risk scoring.
- **5.3 The Beneish M-Score** — Eight ratios that flag possible manipulation.
- **5.4 Earnings-Quality & Accruals Scores** — Quantifying earnings quality.
- **5.5 Capital Efficiency: ROIC vs WACC & the Magic Formula** — Quality and value combined.
- **5.6 Factor Screening: Value, Quality, Momentum** — Combining metrics into ranked screens.

### Module 6: Capstone

- **6.1 Full Analysis Workflow on One Company** — Everything, end to end, on a single name.

## The arc

**Module 1** gets you reading statements like a pro — including the advanced material most courses skip: accrual accounting, earnings quality, and Penman-style reformulation. **Module 2** turns statements into profitability and risk diagnostics (DuPont, RNOA). **Module 3** is relative valuation (multiples done properly). **Module 4** is intrinsic value (DCF, DDM, and Penman's residual-earnings model). **Module 5** is the quantitative scores (Piotroski, Altman, Beneish, factor screens). **Module 6** ties it all together on one company.

---
*Curriculum last rebuilt 2026-06-21. Module 1 is written in full — ask for any other lesson to have it written at the same depth.*