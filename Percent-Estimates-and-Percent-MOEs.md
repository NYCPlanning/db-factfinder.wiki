# Calculating Percent Variables

The [`Calculate` class method `calculate_c_e_m_p_z`](https://github.com/NYCPlanning/db-factfinder/blob/41a7f2f9283de40e367f0332704d74a69c1cfd5a/factfinder/calculate.py#L196-L296) first calculates the estimate and margin of error of a variable, then calculates percent and percent MOE as appropriate.

## Calculating `pff_variable` and `base_variable` estimate and MOEs

Calculating percent estimates and MOEs require the estimate and MOE of the numerator (the PFF variable of interest), as well as the estimate and MOE of the denominator (the variable representing the population of which the PFF variable is a subset). For example, if we were to calculate the estimated percent of workers 16+ who commute by walking, the PFF variable is the the estimated *count* of workers 16+ who commute by walking, while the denominator is the estimated *count* of workers 16+. In our metadata and code, the denominator variables are referred to as "base variables". Base variables for each PFF variable are stored in the metadata, and are accessible as the [`base_variable`](https://github.com/NYCPlanning/db-factfinder/blob/41a7f2f9283de40e367f0332704d74a69c1cfd5a/factfinder/metadata.py#L11) property of an instance of the Variable class.

In the most basic case, calculating the percent and percent MOE occur by first [calling `calculate_e_m`](https://github.com/NYCPlanning/db-factfinder/blob/dev/factfinder/calculate.py#L222) to calculate the estimate and MOE of the pff_variable. Then, `calculate_e_m` gets called [again](https://github.com/NYCPlanning/db-factfinder/blob/41a7f2f9283de40e367f0332704d74a69c1cfd5a/factfinder/calculate.py#L259), instead calculating the estimate and MOE of the associated base variable. 

### Exceptions to calculating base estimate and MOE

**Profile-only variables:** There are several variables where percent and percent MOE are available directly from the Census API. If available, we do not calculate the base estimate and MOE, and instead pull estimate, MOE, percent estimate, and percent MOE from the API directly using [`calculate_e_m_p_z`](https://github.com/NYCPlanning/db-factfinder/blob/41a7f2f9283de40e367f0332704d74a69c1cfd5a/factfinder/calculate.py#L109-L129). This is only possible for census geography types (i.e. non-aggregated geography types), and for variables from the DP-prefixed profile tables. The variables that have percent and percent MOEs available directly from the Census API are listed in the [`profile_only_variables`](https://github.com/NYCPlanning/db-factfinder/blob/dev/factfinder/metadata.py#L85-L94) property of the Metadata class. There are 10 DP-prefixed profile variables that do not have percent estimates and MOEs available, which are listed in the [`profile_only_exceptions`](https://github.com/NYCPlanning/db-factfinder/blob/41a7f2f9283de40e367f0332704d74a69c1cfd5a/factfinder/metadata.py#L50-L61) property of the Metadata class.

**Poverty variables:**

## Combining `pff_variable` and `base_variable` results to calculate `p` and `z`


## Variables without `p` and `z`