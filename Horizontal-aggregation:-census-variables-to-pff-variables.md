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


## Exceptions

### Special variables

### Medians