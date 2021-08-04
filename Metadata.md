# Metadata

## Overview
The pff-factfinder package relies on a series of json metadata files. The primary function of these files is to relate a given fact finder variable to input census variables. Because ACS and census tables can change slightly from year-to-year as the Census Bureau adds, drops, or modifies included variables, the metadata files are specific to a release year. The metadata also contains any other pff-variable level information necessary for calculations.

## Metadata structure
Metadata for a given factfinder variable are structured as follows

```json
{
    "pff_variable": "lgoenlep1",
    "base_variable": "lgbase",
    "census_variable": [
      "C16001_005",
      "C16001_008",
      "C16001_011",
      "C16001_014",
      "C16001_017",
      "C16001_020",
      "C16001_023",
      "C16001_026",
      "C16001_029",
      "C16001_032",
      "C16001_035",
      "C16001_038"
    ],
    "domain": "community_profiles",
    "rounding": 0,
    "source": ""
  }
```

**pff_variable**: The field name, as it appears in the final Population FactFinder data files (not a display name) and as it gets called by the main `Calculate` class

**base_variable**: The pff_variable name of the associated base variable. This is the denominator when calculating percent estimates and percent MOEs

**census_variable**: A list containing all input census variables for a given factfinder variable. These are listed without an "E" or "M" suffix

**domain**: Used for filtering of final outputs. For variables used in Population FactFinder, these are "housing", "demographic", "economic", or "social". For variables used only in the Community Profiles datasets, the domain is "community_profiles".

**rounding**: Variable-specific number of digits for rounding final output estimates and MOEs


## Metadata class

The [`Metadata` class](https://github.com/NYCPlanning/db-factfinder/blob/dev/factfinder/metadata.py) parses and reads the metadata json files. 