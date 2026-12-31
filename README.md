# Copart (CPRT) Valuation: Short Recommendation
A discounted cash flow (DCF) and comparable-companies valuation of Copart, Inc., the online vehicle salvage auction company. All market data, including the 30-year Treasury Yield, is as of the November 13, 2026 close. The DCF values the company as of that date.

Recommendation: short, with a price target of $25.80 against the November 13, 2026 close of $31.83, about 19% downside. The stop-loss is $36.

**Thesis**

Copart's growth has stalled. Revenue grew 0.4% in FY26, or 2.4% excluding hurricane-related volume, while cost per car rose about 13% year over year in Q4.

At 13.4x EV/EBITDA (pre-ACV), Copart trades in line with its peers' 13.2x median even though it grows much more slowly than RB Global and OPENLANE. That multiple implies about 5% growth forever. My forecast supports closer to 2.5%, which is worth about 8.3x.

The Gordon Growth method values Copart at $21.72 per share, 32% below the current price. If Copart keeps its 13.4x multiple, the exit multiple method values it at $29.88, still below today's price. 

**Charts**

The football field shows each method's range of implied share price against the current price, the target, and the stop-loss.

![Valuation football field](CPRT_football_field.png)

Unlevered free cash flow, with actuals for FY24 to FY26 and projections for FY27-FY31.

![Unlevered free cash flow](CPRT_cash_flows.png)

The heat maps show the Gordon Growth price across WACC and terminal growth, and the exit multiple price across WACC and exit multiple. The base case is outlined.

![Price per share sensitivity](CPRT_sensitivity_heatmap.png)

All three charts summarize outputs from the Excel model.

**Results**

| Scenario | Exit multiple | Gordon Growth | Average |
|---|---|---|---|
| Bull | $35.26 | $24.90 | $30.08 |
| **Base** | **$29.88** | **$21.72** | **$25.80** |
| Bear | $25.21 | $19.08 | $22.14 |

Comparable companies (RB Global, OPENLANE, and LKQ, with Carvana shown for reference only):

| Method | Low | Median | High |
|---|---|---|---|
| EV/EBITDA | $20.47 | $30.56 | $34.28 |
| P/E | $29.81 | $34.25 | $56.47 |

The comps point in different directions: EV/EBITDA comes out slightly below the current price and P/E above it. I use them as a cross-check and let the DCF set the target, since RB Global and OPENLANE grow much faster than Copart, LKQ's revenue is shrinking, and none of them are a close match. 

**How the model works**

The workbook has six tabs:

| Tab | What it does |
|---|---|
| Recommendation | Summary, thesis, catalysts, and risks |
| DCF | Five-year projection (FY27 to FY31), unlevered free cash flow, terminal values, share price, and sensitivity tables |
| Assumptions | FY24 to FY26 actuals, forecast drivers, and bull, base, and bear scenarios |
| WACC | Cost of capital from CAPM, using the median unlevered beta of four peers, relevered at Copart's capital structure |
| Exit Multiple | Copart's current EV/EBITDA multiple and the peer multiples |
| Comps | Peer market data, LTM financials, trading multiples, and implied Copart share prices |

Base-case assumptions:
- Revenue growth of 4.8% in FY27 (pre-ACV), stepping down to 2.5% by FY32
- Margins held at FY26 levels, with CapEx at 12% of revenue in line with analyst consensus
- WACC of 9.52% from a 30-year Treasury yield of 5.47%, a 10% expected market return, and a peer median unlevered beta of 0.896
- Terminal value by Gordon Growth at 2.5% and by an exit multiple of 13.4x EV/EBITDA
- Cash flows discounted to the November 13, 2026 valuation date, so FY27's cash flow is 0.71 years away
- Cash reduced by the $1.89 billion Copart spent on ACV Auctions (closed October 16, 2026), then ACV is added back at Copart's multiple

Open the model in Microsoft Excel. The scenario table uses an Excel data table, which other spreadsheet programs do not calculate.

**December 2026 Update**

Copart reported Q1 FY27 on December 1 (revenue $1.21B, up 4.8%, or about 2% excluding the $32M from ACV; adjusted EPS of $0.37 missed estimates) and repurchased about $720M of stock, per the December 9 10-Q. Apart from the 10-Q's figures for what Copart paid for ACV, the model stays frozen at November 13, 2026. 

**Limitations**

- The model handles the ACV Auctions acquisition simply: cash less what Copart spent ($1.72 billion net of ACV's cash, plus $0.18 billion of ACV debt it repaid), plus ACV valued at Copart's multiple on about $75 million of EBITDA. It does not project ACV on its own.
- CapEx is the assumption most open to challenge. The model uses 12% of revenue, in line with FY24, FY25, and analyst consensus as of November 13, 2026. Using FY26's 7.2%, the target rises to about $27.81 (13% downside). The short still holds.
- The Gordon Growth value uses CapEx of 10.5% of revenue (the FY24 to FY26 average) instead of 12%, on the view that Copart will not keep investing that heavily forever.
- The exit method uses Copart's current multiple, which comes from today's share price, so it partly assumes the market has the price right. That is why I treat Gordon Growth as the more conservative method; the target averages both.
- Peer debt leaves out the debt that funds OPENLANE's lending arm, in both the WACC and the comps, since that debt is matched by loans OPENLANE has made to its customers.
- All four peer betas come from Lightyear. Using Yahoo Finance's five-year monthly beta for OPENLANE (1.26 instead of 1.36) would lower WACC to about 9.32% and raise the Gordon Growth value to about $22.27.
- Copart's debt is its lease liabilities, while peer debt excludes operating leases. The difference moves WACC by about 0.02 percentage points.
- Copart's diluted share count is the September 25, 2026 basic count plus FY26 average dilution, and LKQ's share count comes from its July 2026 10-Q cover.
- None of the peers is a close match for Copart. I left Carvana out of the medians because it is a used-car retailer growing about 48% a year.

**Sources**

Copart FY26 Form 10-K, Q1 FY27 Form 10-Q, and Q4 FY25 and FY26 earnings releases; peer Q4 2025 and Q3 2026 earnings releases and 10-Q filings; FRED series DGS30 (30-year Treasury yield); Lightyear (peer betas); and analyst consensus estimates.

*This project is for educational purposes and is not investment advice.*
