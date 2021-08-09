# Medians

Methods for calculating the median estimate and MOE for a given geography are in the [`Median` class](https://github.com/NYCPlanning/db-factfinder/blob/5172b0763f438a53a203d2078ce7be5b05b1fdf6/factfinder/median.py).

## Estimate calculation

Median estimates are calculated from count estimates of binned data. For example, median age estimates are calculated from counts estimates of various age groups (0-4, 5-9, etc.). Calculating median estimates from binned data occurs in the [`median` method](https://github.com/NYCPlanning/db-factfinder/blob/5172b0763f438a53a203d2078ce7be5b05b1fdf6/factfinder/median.py#L29-L64) of the `Median` class. This method calculates the median estimate by:

1) Calculating the sum of all counts (N) within all input bins
2) Using the cumulative distribution of counts within bins, identifies which bin contains N/2
3) Using linear interpolation to estimate where within the bin identified in step 2 the median lies
    - First, the difference between N/2 and the number of units accounted for by all lower bins represents how far within the median-containing bin the median lies.
    - The median is assigned as that difference, times the width of the bin divided by the number of counts in that bin. 
```
Median = (Lower boundary of the median-containing bin) 
          + (N/2 - (Number of units accounted for by bins below median-containing bin)) 
            * (Difference between lower and upper boundaries of the median-containing group) / (Number of counts within the median-containing group)
```

## Top and bottom coding

Some medians undergo top- or bottom-coding, as described in the top_coding and bottom_coding sections of the median [metadata](https://github.com/NYCPlanning/db-factfinder/wiki/Metadata#median-metadata).

If `top_coding` is True, medians falling within the bottom bin are set to the upper bound of the bottom bin. For example, if a geography's median household income is between 0 and 9999 based on the calculations described in the previous section, the median gets set to 9999.
Similarly, if `bottom_coding` is True, medians falling within the top bin are set to the lower bound of the top bin. For example, if a geography's median household income is above 200000 based on the calculations described in the previous section, the median gets set to 200000.

## MOE calculation

Margins of errors for medians are estimated by calculating a confidence interval around a 50% proportion estimate. First, the `Median` class calculates the standard error of a 50% proportion ([`se_50`](https://github.com/NYCPlanning/db-factfinder/blob/5172b0763f438a53a203d2078ce7be5b05b1fdf6/factfinder/median.py#L11-L12)) as:
```
(Design Factor) * ((93/7 * Base) * 2500)) ^ .5
```
where the Base is the sum of frequencies in all bins. 
This standard error is added to and subtracted from 50, creating a 1SE interval around a 50% estimate (with boundaries [`p_lower`](https://github.com/NYCPlanning/db-factfinder/blob/5172b0763f438a53a203d2078ce7be5b05b1fdf6/factfinder/median.py#L13) and [`p_upper`](https://github.com/NYCPlanning/db-factfinder/blob/5172b0763f438a53a203d2078ce7be5b05b1fdf6/factfinder/median.py#L14)). 

Then, `p_lower` and `p_upper` are compared to a cumulative percent distribution, [`cumm_dist`](https://github.com/NYCPlanning/db-factfinder/blob/5172b0763f438a53a203d2078ce7be5b05b1fdf6/factfinder/median.py#L15), to determine which bins contain the confidence interval boundaries. These bins are saved as [`lower_bin`](https://github.com/NYCPlanning/db-factfinder/blob/5172b0763f438a53a203d2078ce7be5b05b1fdf6/factfinder/median.py#L16-L19) and [`upper_bin`](https://github.com/NYCPlanning/db-factfinder/blob/5172b0763f438a53a203d2078ce7be5b05b1fdf6/factfinder/median.py#L20-L23).

From here, `lower_bin`, `upper_bin`, and the ranges are used to calculate the following 4 values:
- A1: The lower end of the range associated with the bin
- A2: The lower end of the range associated with the next highest bin
- C1: The cumulative percentage of units strictly less than A1 (all units accounted for by bins up to the one containing the boundary)
- C2: The cumulative percentage of units strictly less than A2 (all units accounted for by bins up to and including the one containing the boundary)

Calculation of A1, A2, C1, C2 for a given p occurs in the method [`base_case`](https://github.com/NYCPlanning/db-factfinder/blob/5172b0763f438a53a203d2078ce7be5b05b1fdf6/factfinder/median.py#L86-L93).

A1, A2, C1, and C2 get calculated relative to both `lower_bin` and `upper_bin` by calling `base_case` where `_bin = lower_bin` and then `_bin = upper_bin`. For example, `A1_l` is the lower end of the range associated with the bin containing `p_lower` (`lower_bin`).  `A1_u` is the lower end of the range associated with the bin containing `p_upper` (`upper_bin`). In general, if `lower_bin` = `upper_bin`, `A1_l = A1_u`, etc.








