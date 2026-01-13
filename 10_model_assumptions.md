# Model Assumptions

## Canonical Date table
- Date table name: 'Calendar'
- Date column: 'Calendar'[Date]
- Date table is marked as Date table in Power BI.
- Date table has contiguous daily dates
- Use the following DAX code to generate date table. Replace MinYear and _MaxYear values to reflect min and max year in fact tables:
```
Calendar = VAR _TodayDate = TODAY()

  

VAR _MinYear = 2025

VAR _MaxYear = 2026

  

VAR _dates =

    CALENDAR(

        DATE(_MinYear, 01, 01),

        DATE(_MaxYear, 12, 31)

    )

  

VAR _startperiod = MINX(_dates, [Date])

  

RETURN

    ADDCOLUMNS(

        _dates,

        "Year", YEAR([Date]),

        "Day of Week", [Date],

        "Half Of Year",

            DATE(

                YEAR([Date]),

                ROUNDDOWN((MONTH([Date]) - 1) / 6, 0) + 1,

                01

            ),

        "Quarter",

            EDATE(_startperiod, DATEDIFF(_startperiod, [Date], QUARTER) * 3)

                + QUARTER([Date]) - 1,

        "Month", EOMONTH([Date], -1) + 1,

        "Closed Period", [Date] <= _TodayDate,

        "Current Month", EOMONTH([Date], 0) = EOMONTH(_TodayDate, 0),

        "Current Quarter", QUARTER([Date]) = QUARTER(_TodayDate) && YEAR([Date]) = YEAR(_TodayDate)

    )

```


## Relationships
- Fact tables relate to 'Date' via a date key column.
- When multiple date relationships exist (OrderDate, ShipDate, etc.), use USERELATIONSHIP in measures.

## Base measures
Always build TI measures from base measures such as:
- [Sales Amount] = SUM('Sales'[Amount])
- [Units] = SUM('Sales'[Quantity])

Time intelligence measures must reference base measures, not raw columns.
