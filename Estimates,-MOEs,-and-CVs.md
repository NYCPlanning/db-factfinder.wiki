# Calculating Estimate and MOE of PFF variables

Calculate class method [`calculate_c_e_m_p_z`](https://github.com/NYCPlanning/db-factfinder/blob/8df9cc64c7649fe9a366cf8ef7b85d75da17cbbc/factfinder/calculate.py#L196-L296) is the entry function into all logic for calculating non-rounded c, e, m, p, and z for a given PFF variable.

This method first [creates an instance](https://github.com/NYCPlanning/db-factfinder/blob/8df9cc64c7649fe9a366cf8ef7b85d75da17cbbc/factfinder/calculate.py#L2050) of the [Variable class](https://github.com/NYCPlanning/db-factfinder/blob/8df9cc64c7649fe9a366cf8ef7b85d75da17cbbc/factfinder/metadata.py#L6-L41), so that all of the metadata associated with the PFF variable is easily accessible. For more information about metadata, see the [metadata documentation page](https://github.com/NYCPlanning/db-factfinder/wiki/Metadata).

## Basic estimate and MOE workflow

The most straight-forward workflow for calculating estimates and MOEs of a given PFF variable is defined in the [`calculate_e_m` method](https://github.com/NYCPlanning/db-factfinder/blob/292ffb038c09c54a4e15c298a9b7c6197e4c1965/factfinder/calculate.py#L45-L90). This is the workflow for non-median, non-special variables.

1) **Determine from & to geography types:** In cases where the requested geography type is not a standard Census geography, block group-, or tract-level data get aggregated to produce the requested estimates and MOEs. Logic and lookups necessary for geographic aggregation are year-specific python files in the [geography directory](https://github.com/NYCPlanning/db-factfinder/tree/dev/factfinder/geography). Each of these files defines an `AggregatedGeography` class, which contains an [`options` property](https://github.com/NYCPlanning/db-factfinder/blob/292ffb038c09c54a4e15c298a9b7c6197e4c1965/factfinder/geography/2010.py#L187-L205) of the form:

```
    {
        "decennial": {
            "tract": {"NTA": self.tract_to_nta, "cd": self.tract_to_cd},
            "block": {
                "cd_fp_500": self.block_to_cd_fp500,
                "cd_fp_100": self.block_to_cd_fp100,
                "cd_park_access": self.block_to_cd_park_access,
            },
        },
        "acs": {
            "tract": {"NTA": self.tract_to_nta, "cd": self.tract_to_cd},
            "block group": {
                "cd_fp_500": self.block_group_to_cd_fp500,
                "cd_fp_100": self.block_group_to_cd_fp100,
                "cd_park_access": self.block_group_to_cd_park_access,
            },
        },
   }
```

These lookups determine the necessary geography to download from the Census API in order to produce output for the requested geotype. For example, calculating ACS data at the NTA-level (the "to geography") requires raw data at the tract-level (the "from geography"), while calculating ACS data for the irregular park access region within each community district (cd_park_acess), requires raw data at the block group-level.

2) **Download input data:** Once the necessary raw data geography format is identified, all necessary census variables are downloaded using the [`Download` class](https://github.com/NYCPlanning/db-factfinder/blob/292ffb038c09c54a4e15c298a9b7c6197e4c1965/factfinder/download.py#L14-L177). For more information on downloading data from the Census API using this class, see the ["Downloading data from the API" documentation page](https://github.com/NYCPlanning/db-factfinder/wiki/Downloading-data-from-the-API).

3) **Aggregate horizontally:** If a pff_variable is a sum of multiple, mutually-exclusive census variables, the data downloaded in step 2 gets aggregated "horizontally." For example, if `PFF Variable = Input 1 + Input 2`, horizontal aggregation first combines the two input census variables to calculate a PFF variable estimate and MOE for each row of the input data. For more information on this form of aggregation, see the ["Horizontal aggregation" documentation page](https://github.com/NYCPlanning/db-factfinder/wiki/Horizontal-aggregation:-census-variables-to-pff-variables).

4) **Aggregate vertically:** In cases where the requested geography is not a Census geography, the results of step 3 undergo "vertical" aggregation. For example, rows containing tract-level estimates and MOEs for a given PFF variable get combined to produce NTA-level estimates and MOEs. For more information on this form of aggregation, see the ["Vertical aggregation" documentation page](https://github.com/NYCPlanning/db-factfinder/wiki/Vertical-aggregation:-small-to-large-geographies).

## Estimate & MOE workflow exceptions

Several variables require slight modifications to the workflow above. 

- **Medians:**
- **Special variables:**
- **Profile-only variables:**


## Performance enhancements with cacheing and multiprocessing

## Calculating coefficient of variation

After e and m are calculated in `calculate_c_e_m_p_z`, c [is calculated](https://github.com/NYCPlanning/db-factfinder/blob/8df9cc64c7649fe9a366cf8ef7b85d75da17cbbc/factfinder/calculate.py#L295), using the function [`get_c`](https://github.com/NYCPlanning/db-factfinder/blob/8df9cc64c7649fe9a366cf8ef7b85d75da17cbbc/factfinder/utils.py#L24-L28).

If the estimate is 0 or the MOE is NULL, then c is NULL. Otherwise, `c = m / 1.645 / e * 100`. 