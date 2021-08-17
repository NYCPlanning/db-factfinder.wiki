# Aggregating small areas to larger areas

If the requested geography type is not a Census geography, tract- or block-group level PFF data are aggregated to calculate e, m, p, and z for larger geographies. For example, rows containing tract-level estimates and MOEs for a given PFF variable get combined to produce NTA-level estimates and MOEs.

In general, aggregate geography types include:
- NTA
- CDTA (post 2020)
- Portion of Community Districts within 100 year floodplain
- Portion of Community Districts within 500 year floodplain
- Portion of Community Districts within walking distance of a park

> Note: when converting data published in 2010 geographies to 2020 geographies, 2020 census tracts function as an aggregate geography type 

## Geographic relationships

## `AggregateGeography` Class

## Calculating aggregate estimates

## Calculating aggregate MOEs

## Special case: Converting 2010 to 2020 geographies