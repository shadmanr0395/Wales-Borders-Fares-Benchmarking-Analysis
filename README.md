# Wales & Borders Fares Structure Benchmarking

I built this project to test whether Transport for Wales' fare structure behaves consistently across its network or drifts route by route. It started as a way to speak directly to a Pricing and Reservations role at TfW, but it stands on its own as an independent pricing analysis, not tied to any single application.

## What this is

A cross sectional comparative pricing analysis, not a time series. I compared fare relationships across different routes and ticket types at a single snapshot in time to look for consistent structural patterns, the kind of check a pricing analyst runs to verify a pricing system is applying its rules uniformly rather than drifting route by route.

## Data sources

- National Rail Data Portal (opendata.nationalrail.co.uk), RJIS fares feed dated 28 Jul 2026, for station reference data and restriction rules
- BR Fares (brfares.com), under the RSP Data Licence, fares period from 5 Jul 2026, for real published TfW ticket prices

I pulled 67 uniquely identified Wales & Borders stations with real NLC and CRS codes, 12 restriction records tied to Wales corridors, and 46 real fare rows across 6 routes (Swansea, Newport, Brecon, Carmarthen, and Bridgend, each benchmarked against Cardiff Central), covering Anytime, Off-Peak, Season, Advance, and PAYG products in Standard and First class where available.

One honest limitation worth naming upfront. Actual fare prices also live in an industry file called FFL, a fixed width format with no headers, no delimiters, and no reliable public byte position spec. I found a row with a price like number buried in it but had no way to confirm with certainty whether it was pounds, pence, or a partial field. Rather than guess, I abandoned that file and pulled prices from BR Fares instead, a public and citable source.

![Fares data](Fares.png)

## Method

Every finding tab pulls its numbers live from the Fares tab using SUMIFS for price lookups and COUNTIFS for existence and coverage checks. I deliberately used these over newer functions like XLOOKUP or FILTER, since SUMIFS and COUNTIFS calculate reliably across every version of Excel and LibreOffice, while newer functions can silently fail in some environments. I also fixed a real data type bug along the way, prices were originally stored as text strings, which was silently breaking every formula.

## Findings

**Finding 1, Advance Booking Horizon Pricing.** I tracked all 11 Advance Single fare tiers on the Brecon to Cardiff Central route, from the widest booking window (£16.20) down to the narrowest (£8.90), a 45.1% total spread. The step sizes between tiers are not uniform, mid window tiers compress to roughly 3% steps while the final tiers widen to 7% to 8%, which could reflect a deliberate yield strategy protecting late window revenue.

![Finding 1, Advance Booking Horizon Pricing](Findings%201.png)

**Finding 2, Peak Time Restriction Coverage.** I checked which routes carry the AW restriction code, the weekday peak hour ban on Off-Peak Day tickets. Confirmed present on 3 of 5 routes (Swansea, Newport, Bridgend), the other 2 were not tested because I had captured a different product for those routes, a data collection gap rather than evidence those routes lack the restriction.

![Finding 2, Peak Time Restriction Coverage](Findings%202.png)

**Finding 3, First Class Premium Consistency.** Across 12 valid same product pairs spanning 4 routes, First Class costs sit in an unusually tight band, 59.5% to 60.0% more than Standard, averaging 59.8%. That consistency across completely different routes and products suggests TfW applies something close to a fixed formulaic multiplier for First Class rather than pricing each route's premium independently, the strongest finding in the project.

![Finding 3, First Class Premium Consistency](Findings%203.png)

**Finding 4, Season Ticket Breakeven.** For the 4 routes with both a 7 Day Season and an Anytime Day Return fare, I calculated how many return trips it takes for the season ticket to pay for itself. Also strikingly consistent, 3.42 to 3.66 trips, regardless of whether the route was short (Bridgend) or long (Carmarthen), suggesting TfW's season pricing targets roughly the same weekly usage threshold network wide.

![Finding 4, Season Ticket Breakeven](Findings%204.png)

**Finding 5, Off-Peak vs Anytime Savings.** Less consistent than Findings 3 and 4, savings ranged from 3.3% (Swansea) to 10.9% (Bridgend) across the 3 routes where both products existed, a real but secondary finding that clearly does not follow a fixed rule.

![Finding 5, Off-Peak vs Anytime Savings](Findings%205.png)

**Finding 6, PAYG Daily Cap Savings.** Only 2 routes had this product captured, and the saving varied a lot between them, 20.3% on Newport versus 7.6% on Bridgend, roughly a 3x difference, flagged as real but route specific rather than a network wide pattern.

![Finding 6, PAYG Daily Cap Savings](Findings%206.png)

## Dashboard

I split all six findings into dedicated tabs, then built a Dashboard tab with six charts, one per finding, all wired to the same live cells so the whole workbook recalculates if the underlying fare data ever changes.

![Dashboard](Dashboard.png)

## Known limitations

- Restriction codes used in the Fares tab (AW, 8A, WW, AE) are not yet matched to full rule text in the Restrictions tab
- Advance fare tier order for Brecon to Cardiff Central was assumed by price, not confirmed against actual booking dates

## Files

- `Wales_Fares_Project.xlsx`, full workbook with Dashboard, README, Fares, Stations, Restrictions, and six Finding tabs
