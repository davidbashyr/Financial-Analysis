# Financial-Analysis
Finance Projects - Independent Research (2025)
Three self-initiated projects built to practice real investment banking workflows - DCF modelling, M&A deal analysis, and trading comps. All built in Excel using public filings, Bloomberg data, and Capital IQ proxies. Spanish-focused companies throughout.

Project 1: DCF Valuation: Iberdrola S.A.
What it is: A full discounted cash flow model for Iberdrola, one of the world's largest renewable energy utilities (listed in Madrid as IBE SM).
Why Iberdrola: The company is at a genuinely interesting inflection point — it's spending heavily on offshore wind while its core regulated networks business keeps throwing off predictable cash flows. That mix of stability and growth makes it a good candidate for a DCF.
What I built:

10-year free cash flow projection split into two phases: a faster growth period (years 1–5, driven by offshore wind coming online) and a slower, more mature phase (years 6–10)
WACC of 7.1%, derived from scratch using CAPM — Spanish government bond as the risk-free rate, Damodaran's Eurozone equity risk premium, and a beta pulled from Bloomberg
Terminal value using Gordon Growth Model (2.5% long-run growth)
Sensitivity tables across WACC ±1% and terminal growth ±0.5% — the model spits out a full 5×5 matrix of implied share prices
Base case implies roughly 12% upside to where the stock was trading when I ran this, which lines up with the offshore wind pipeline being underappreciated in the current price

Files: DCF_Iberdrola_2025.xlsx

Project 2: M&A Case Study: BBVA's Hostile Bid for Banco Sabadell
What it is: A deal analysis of BBVA's attempted €11.5bn all-share hostile takeover of Banco Sabadell — one of the biggest and most contested M&A stories in European banking in recent years.
Why this deal: It had everything: a hostile approach (rare in banking), serious regulatory complexity, a target that fought back hard, and a genuinely interesting question about whether the deal actually makes financial sense for BBVA shareholders given the all-share structure.
What I built:

Full deal overview: offer terms, exchange ratio (1 BBVA share per 5.02 Sabadell shares), premium to undisturbed price (~30%), and a breakdown of where the deal stood regulatorily as of early 2025
Strategic rationale analysis: cost synergies (BBVA guided €850m–€1.1bn), revenue synergies, efficiency ratio targets, and what they'd do with TSB (Sabadell's UK subsidiary)
An accretion/dilution model: built a simplified combined P&L, modelled synergy phasing (20% in year 1, 70% in year 2, 100% by year 3), and calculated EPS impact on BBVA under both scenarios
Conclusion: deal is dilutive in year 1 because of the share issuance, but accretive by year 2 under the base case — and by ~8% by year 3 if synergies hit the upper end
Valuation comparison benchmarking the offer multiples (P/TBV, P/E) against selected European bank M&A precedents

Files: MA_BBVA_Sabadell_2025.xlsx

Project 3: Comparable Company Analysis: Spanish Mid-Cap TMT
What it is: A trading comps table covering 12 Spanish mid-cap companies across tech, telecoms, and adjacent sectors — built to derive implied valuation ranges for a hypothetical target.
Why this: Comps tables are one of the most fundamental tools in any deal process. I wanted to build one from scratch rather than just export one from a database — that means making judgment calls about which companies actually belong in the set, how to normalise the numbers, and what the stats actually tell you.
What I built:

12-company comps table: Amadeus IT, Indra, Cellnex, Solera, Applus, Fluidra, Técnicas Reunidas, and others — covering a range of tech-adjacent businesses listed in Spain
Four multiples: EV/EBITDA, EV/Revenue, P/E, P/FCF — all normalised (one-off restructuring charges stripped out, IFRS 16 leases treated consistently, negative earnings companies flagged and excluded from stats)
Outlier identification: companies trading more than one standard deviation from the group mean are highlighted — Cellnex and Técnicas Reunidas both get flagged for different reasons
Applied the comps to a hypothetical Spanish IT Services target (€520m revenue, 25% EBITDA margin) and built a football field showing the implied share price range across all four methodologies
25th–75th percentile range implies the target is modestly undervalued at current market price

Files: Comps_SpanishTMT_2025.xlsx

Tools & sources

Excel / openpyxl for model construction
Bloomberg Terminal — share prices, beta, bond yields, consensus estimates
Capital IQ proxies — EV, revenue, EBITDA screens for comps
Company annual reports — Iberdrola FY2024, BBVA FY2024, Sabadell FY2024
CNMV filings — for the BBVA/Sabadell deal documents
Damodaran (NYU) — Eurozone equity risk premium
