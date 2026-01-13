# DAX Style Guide

## General
- Measure names: Title Case, concise, business-friendly.
- Use VAR for readability and to prevent repeated evaluation.
- Keep measures single-purpose; compose using other measures.

## Preferred functions/patterns
- Scalar selection: SELECTEDVALUE()
- Safe blank handling: COALESCE()
- Explicit filter clearing: REMOVEFILTERS()
- Preserve slicers: KEEPFILTERS()
- Relationship switching: USERELATIONSHIP()
- Safe division: DIVIDE(numerator, denominator, BLANK())

## Avoid unless necessary
- EARLIER / EARLIEST
- ALL(Table) to “fix totals” (usually wrong)
- Implicit measures from columns
- Overuse of SUMX on large fact tables

## Formatting
Use this structure:
Measure Name =
VAR __x = ...
VAR __y = ...
RETURN
    ...
