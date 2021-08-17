# Aggregating small areas to larger areas

If the requested geography type is not a Census geography, tract- or block-group level PFF data are aggregated to calculate e, m, p, and z for larger geographies. For example, rows containing tract-level estimates and MOEs for a given PFF variable get combined to produce NTA-level estimates and MOEs.

In general, aggregate geography types include:
- NTA
- CDTA (post 2020)
- Portion of Community Districts within 100 year floodplain
- Portion of Community Districts within 500 year floodplain
- Portion of Community Districts within walking distance of a park

> Note: when converting data published in 2010 geographies to 2020 geographies, 2020 census tracts function as an aggregate geography type. 

## Geographic relationships

Relationships between geographic areas are maintained in the directory [`data/lookup_geo`](https://github.com/NYCPlanning/db-factfinder/tree/dev/factfinder/data/lookup_geo). Lookups are specific to the latest decennial census year, since tract boundaries change each decade. When the `Calculate` class is initialized, the [specified geography year](https://github.com/NYCPlanning/db-factfinder/blob/292ffb038c09c54a4e15c298a9b7c6197e4c1965/factfinder/calculate.py#L20) determines which spatial lookup is referenced.

## `AggregateGeography` Class

Each decennial year corresponds with a different version of the `AggregateGeography` class. These classes are defined in year-specific python files in the [geography directory](https://github.com/NYCPlanning/db-factfinder/tree/dev/factfinder/geography).

### Class properties and methods
**lookup_geo:** The `AggregateGeography` class (for both years) contains a property [`lookup_geo`](https://github.com/NYCPlanning/db-factfinder/blob/292ffb038c09c54a4e15c298a9b7c6197e4c1965/factfinder/geography/2010.py#L17-L38). This property is a DataFrame with parsed columns from the geographic lookups in the data directory.

**options:**

**aggregated_geography:**

**format_geoid:**

**Functions to convert smaller to larger geography types**



## Calculating aggregate estimates

## Calculating aggregate MOEs

## Special case: Converting 2010 to 2020 geographies