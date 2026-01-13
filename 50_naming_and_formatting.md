# Naming & Formatting

## Measure naming
- Base measures: short nouns (e.g., [Sales Amount], [Units], [Gross Margin])
- Derived measures use suffixes:
  - LY, YoY, YoY %, MTD, QTD, YTD, Rolling 12M, PM, MoM, MoM %

Examples:
- [Sales Amount]
- [Sales Amount LY]
- [Sales Amount YoY]
- [Sales Amount YoY %]
- [Sales Amount YTD]

## Formatting rules
- Currency measures: format as currency (model format string, not via DAX).
- Percent measures: format as percentage.
- Whole numbers: no decimals unless required.
- Numbers: always use thousands separator

## Comments
Use short comments only when assumptions matter:
  // Uses canonical Date table 'Date'[Date]
