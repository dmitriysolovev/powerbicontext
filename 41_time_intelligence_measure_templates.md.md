# Time Intelligence Measure Templates (COPY THESE PATTERNS)

Assume a base measure [Base].
Assume 'Date'[Date] is a column in date table. If date table has another name, for example 'Calendar' use it - 'Date'[Date]

## Previous Year (LY)
[Base] LY =
CALCULATE(
    [Base],
    DATEADD('Date'[Date], -1, YEAR)
)

## YoY Delta
[Base] YoY =
VAR __Current = [Base]
VAR __LY = [Base] LY
RETURN
    IF(
        ISBLANK(__Current) && ISBLANK(__LY),
        BLANK(),
        __Current - __LY
    )

## YoY %
[Base] YoY % =
VAR __YoY = [Base] YoY
VAR __LY = [Base] LY
RETURN
    DIVIDE(__YoY, __LY, BLANK())

## MTD / QTD / YTD
[Base] MTD =
CALCULATE([Base], DATESMTD('Date'[Date]))

[Base] QTD =
CALCULATE([Base], DATESQTD('Date'[Date]))

[Base] YTD =
CALCULATE([Base], DATESYTD('Date'[Date]))

## Rolling 12 months
[Base] Rolling 12M =
VAR __MaxDate = MAX('Date'[Date])
RETURN
    CALCULATE(
        [Base],
        DATESINPERIOD('Date'[Date], __MaxDate, -12, MONTH)
    )

## Prior Month (PM)
[Base] PM =
CALCULATE(
    [Base],
    DATEADD('Date'[Date], -1, MONTH)
)

## MoM Delta / MoM %
[Base] MoM =
VAR __Current = [Base]
VAR __PM = [Base] PM
RETURN
    IF(
        ISBLANK(__Current) && ISBLANK(__PM),
        BLANK(),
        __Current - __PM
    )

[Base] MoM % =
VAR __MoM = [Base] MoM
VAR __PM = [Base] PM
RETURN
    DIVIDE(__MoM, __PM, BLANK())
