# Combining census variables to create pff-variables

## Sums of census variables

In order to calculate estimates and margins of error for pff variables, input census variables undergo up to two forms of aggregation. We describe these as "horizontal" and "vertical" aggregation, referring to summing tables over either columns or rows. For example, refer to the simplified example below. 

| geoid | Input Estimate 1 | Input MOE 1 | Input Estimate 2 | Input MOE 2 |
| ----- | ---------------- | -- | ---------------- | -- |
| tract 1 | 10 | 1 | 20 | 2 |
| tract 2 | 30 | 3 | 40 | 4 |


### Calculating estimates of sums

Several population factfinder variables are sums of more granular, mutually exclusive inputs. For example, counts representing a population under 18 might come from the aggregated counts of several childhood age bins (i.e. 0-4, 4-10, 10-15, 15-18). Or, a variable might reflect a sum over male- and female-specific counts. This form of aggregation is "horizontal." In our simplified case, the tract-level counts for a variable comprised of two inputs would be:

| geoid | PFF Variable Estimate | 
| ----- | ---------------- |
| tract 1 | 10 + 20  = 30 |
| tract 2 | 30 + 40  = 70 |

### Calculating MOEs of sums

Because input variables are (presumably) independent, the margin of error for aggregations are a simple root sum-of-squares of input margins of error.

| geoid | PFF Variable MOE | 
| ----- | ---------------- |
| tract 1 | sqrt(1^2 + 2^2) = sqrt(5) |
| tract 2 | sqrt(3^2 + 4^2)  = sqrt(25) |


## Implementation

Horizontal aggregation happens in the [`aggregate_horizontal`](https://github.com/NYCPlanning/db-factfinder/blob/5172b0763f438a53a203d2078ce7be5b05b1fdf6/factfinder/calculate.py#L89-L104) method of the `Calculate` class.

## Exceptions

Not all pff variables are simple sums of census variables. There are two types of non-sum combinations of census variables: medians and special variables.

### Special variables
PFF variables that are non-sum, non-median combinations of census variables are referred to as  "special variables". These include: 
- `hovacrtm`
- `percapinc`
- `mntrvtm`
- `mnhhinc`
- `avghhsooc`
- `avghhsroc`
- `avghhsz`
- `avgfmsz`
- `hovacrt`
- `rntvacrt`
- `wrkrnothm`

Estimate and MOE calculation for special variables occurs in the method [`calculate_e_m_special`](https://github.com/NYCPlanning/db-factfinder/blob/5172b0763f438a53a203d2078ce7be5b05b1fdf6/factfinder/calculate.py#L179-L191) of the `Calculate` class. After downloading the estimates and MOEs of necessary input variables, this function then calls one of the pff variable-specific functions in [`special.py`](https://github.com/NYCPlanning/db-factfinder/blob/5172b0763f438a53a203d2078ce7be5b05b1fdf6/factfinder/calculate.py#L179-L191) to combine inputs.

### Medians

Several PFF variables are medians, rather than counts. These include:
- `mdage`
- `mdhhinc`
- `mdfaminc`
- `mdnfinc`
- `mdewrk`
- `mdemftwrk`
- `mdefftwrk`
- `mdrms`
- `mdvl`
- `mdgr`

For more detail on median calculation, as implemented in the [`Median` class](https://github.com/NYCPlanning/db-factfinder/blob/dev/factfinder/median.py), see the [median calculation documentation page](https://github.com/NYCPlanning/db-factfinder/wiki/Median-calculations).