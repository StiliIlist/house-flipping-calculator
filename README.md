# House Flipping Calculator — Financial Modeling Prototype

**Supporting portfolio project | Scenario economics**

A browser-based calculator organized around purchase and acquisition, renovation, carrying costs, sale assumptions and project analysis.

[View application source](index.html). Open a local copy and test with hypothetical inputs.

## Limitations
Illustrative decision support only. Calculations, taxes, financing, transaction costs and sensitivity to assumptions require independent verification. Not a valuation, investment recommendation or guarantee of profit.

## Featured operations management portfolio
[Explore the curated portfolio](https://github.com/StiliIlist/vendor-scaled-operations-lab-Select-Public./blob/main/PORTFOLIO.md).


## Model and acceptance guide

[index.html](index.html) contains the interface and calculation logic. Source-observed relationships: renovation total = base renovation + contingency; carrying total = monthly carrying × months; total investment = acquisition + renovation + carrying; net proceeds = sale price − selling costs; profit = net proceeds − total investment; ROI = profit / investment × 100 when investment is positive.

Example: $200,000 acquisition, $40,000 renovation, $10,000 carrying, $290,000 sale and $15,000 selling costs → investment $250,000, net proceeds $275,000, profit $25,000, ROI 10%. These are hypothetical numbers, not a tested application run or investment outcome.

Test zero investment, negative profit, cost overruns, holding-period increases, decimal rounding and input validation. Verify whether all relevant financing, tax and sale costs are represented before relying on results. ROI here is simple project return, not annualized or cash-on-cash return.
