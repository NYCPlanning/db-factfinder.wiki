Welcome to the db-factfinder wiki! 

In the following pages, you will find documentation about the methodology used to create the data driving the Population Fact Finder application. The package we've created for this purpose serves other purposes, too, such as calculating ACS data for various community district geographies for the [community profiles dataset](https://github.com/NYCPlanning/db-community-profiles).

- [Calculating Estimates, MOEs, and CVs](https://github.com/NYCPlanning/db-factfinder/wiki/Estimates,-MOEs,-and-CVs), which relies on:
   - [Parsing metadata](https://github.com/NYCPlanning/db-factfinder/wiki/Metadata)
   - [Downloading raw data from the API](https://github.com/NYCPlanning/db-factfinder/wiki/Downloading-data-from-the-API)
   - [Transforming census variables into PFF variables](https://github.com/NYCPlanning/db-factfinder/wiki/Horizontal-aggregation:-census-variables-to-pff-variables)
      - Which in some cases requires [computing medians from binned data](https://github.com/NYCPlanning/db-factfinder/wiki/Median-calculations)
   - [Aggregating smaller geographies into larger geographies](https://github.com/NYCPlanning/db-factfinder/wiki/Vertical-aggregation:-small-to-large-geographies)
       - Occasionally with the additional step of [converting 2010 geographies into 2020 geographies](https://github.com/NYCPlanning/db-factfinder/wiki/Converting-2010-to-2020-geographies)
- [Calculating Percent Estimates and Percent MOEs](https://github.com/NYCPlanning/db-factfinder/wiki/Percent-Estimates-and-Percent-MOEs)
- [Cleaning, formatting, and rounding the results](https://github.com/NYCPlanning/db-factfinder/wiki/Final-output-cleaning)