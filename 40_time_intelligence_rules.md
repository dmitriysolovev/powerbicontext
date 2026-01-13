# Time Intelligence Rules (MUST FOLLOW)

## Preconditions
- Always use the canonical Date table: 'Date'[Date] or 'Calendar'[Date]
- Never use built-in "Auto Date/Time" tables.
- Never use fact-table date columns directly in DATESYTD/DATEADD/etc.

## Required TI functions to prefer
- DATEADD for shifts (YoY, MoM, QoQ)
- DATESYTD / DATESQTD / DATESMTD for period-to-date
- SAMEPERIODLASTYEAR only if date table is contiguous and standard calendar; otherwise prefer DATEADD(..., -1, YEAR)
- DATESINPERIOD for rolling windows
- STARTOFMONTH/ENDOFMONTH only when needed

## Standard TI design
1) Create base measures first (e.g., [Sales Amount]).
2) Create TI measures referencing base measures:
   - [Sales Amount PY]
   - [Sales Amount YoY]
   - [Sales Amount YoY %]
   - [Sales Amount MTD], [Sales Amount YTD]
   - Rolling 12M, etc.

## Base set of TI measures
1. By default suggest using Calculation Groups instead of creating measures
2. If user confirms using measures for TI, create the following set of measures:
	- PY
	- YoY
	- YoY %
	- PM
	- MoM
	- MoM %
	- YTD

## Blank handling policy
- If base measure is BLANK, TI measure returns BLANK (do not force 0 unless explicitly requested).
- Use DIVIDE for percent measures.

## Multiple date relationships
If business requires (Ship Date vs Order Date):
- Use USERELATIONSHIP('Fact'[ShipDate], 'Date'[Date]) inside CALCULATE.
- Still apply TI functions on 'Date'[Date].
