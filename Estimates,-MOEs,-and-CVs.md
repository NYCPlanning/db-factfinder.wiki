# Calculating Estimate and MOE of PFF variables

Calculate class method [`calculate_c_e_m_p_z`](https://github.com/NYCPlanning/db-factfinder/blob/8df9cc64c7649fe9a366cf8ef7b85d75da17cbbc/factfinder/calculate.py#L196-L296) is the entry function into all logic for calculating non-rounded c, e, m, p, and z for a given PFF variable.

This method first [creates an instance](https://github.com/NYCPlanning/db-factfinder/blob/8df9cc64c7649fe9a366cf8ef7b85d75da17cbbc/factfinder/calculate.py#L2050) of the [Variable class](https://github.com/NYCPlanning/db-factfinder/blob/8df9cc64c7649fe9a366cf8ef7b85d75da17cbbc/factfinder/metadata.py#L6-L41), so that all of the metadata associated with the PFF variable is easily accessible. For more information about metadata, see the [metadata documentation page](https://github.com/NYCPlanning/db-factfinder/wiki/Metadata).

## Basic estimate and MOE workflow

1) Determine from & to geography types

2) Download input data

3) Aggregate horizontally

4) Aggregate vertically

## Estimate & MOE workflow exceptions

## Performance enhancements with cacheing and multiprocessing

## Calculating coefficient of variation