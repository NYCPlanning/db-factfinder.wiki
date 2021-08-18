## Overview

In order to facilitate time-series analysis of demographic trends, data originally released in 2010 census geographies need to be converted to 2020 census geographies. This involves allocating count values in 2010 census tracts to 2020 tracts, accounting for tract splits or merges. In cases of tract splits, counts from the 2010 tract-level data are distributed to the multiple 2020 tracts in a way that is proportional to the 2010 population distribution within the tract. DCP uses a one-to-one relationship between 2010 blocks and 2020 blocks in order to estimate the proportion of 2010 population contained within each new tract. 

For example:
- 2010 tract 1 (containing 8 blocks) split into 2020 tracts 1.1 (containing blocks 1, 2, 3 and 4) and 1.2 (containing blocks 5, 6, 7, and 8)
- In 2010, tract 1 had a total population of 4000, made up of:
    - Block 1: 1000
    - Block 2: 500
    - Block 3: 1000
    - Block 4: 500
    - Block 5: 200
    - Block 6: 200
    - Block 7: 500
    - Block 8: 100
- The 2010 population contained in the blocks now associated with each of the 2020 tracts is:
    - Tract 1.1 (blocks 1-4): 1000 + 500 + 1000 + 500 = 3000
    - Tract 1.2 (blocks 5-8): 200 + 200 + 500 + 100 = 1000
- The proportion of total 2010 population in the blocks now associated with each of the 2020 tracts is:
    - Tract 1.1: 75%
    - Tract 1.2: 25%


These proportions are contained in [`ratio.csv`](https://github.com/NYCPlanning/db-factfinder/blob/dev/factfinder/data/lookup_geo/2010_to_2020/ratio.csv), in the following format (using the above example for demonstration):

boroct2020 | boroct2010	| ratio
-- | -- | --
1.1 | 1 | .75
1.2 | 1 | .25

These ratios are used to proportionately allocate count values from 2010 to 2020 tracts. Tract-to-tract conversion is the first step before higher-level spatial aggregation. For more information about aggregating census tracts into larger geographies, see the [vertical aggregation documentation page](https://github.com/NYCPlanning/db-factfinder/wiki/Vertical-aggregation:-small-to-large-geographies).

## Calculating 2020 tract-level estimates

## Calculating 2020 tract-level MOEs





![factfinder_convert](https://user-images.githubusercontent.com/12535039/120022785-e3b45280-bfba-11eb-84a3-9b36776f0761.png)