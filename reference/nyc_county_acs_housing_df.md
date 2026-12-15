# New York City housing units, tenure, and value by county, ACS 5-year

Housing-unit counts, occupancy, tenure, value, rent, and year built from
the 2020-2024 American Community Survey 5-year release for the five New
York City counties (boroughs). Each estimate is accompanied by its 90%
margin of error, with the suffix `_moe`. The county-level counterpart of
[nyc_tract_acs_housing_df](https://kjhealy.github.io/nycdemog/reference/nyc_tract_acs_housing_df.md).
Joins to
[nycmaps::nyc_boros_sf](https://kjhealy.github.io/nycmaps/reference/nyc_boros_sf.html)
via the `county` column, which matches
`nycmaps::nyc_boros$short_county_name`.

## Usage

``` r
nyc_county_acs_housing_df
```

## Format

A tibble with 5 rows and 23 columns:

- geoid:

  5-character county GEOID.

- county:

  NYC county (borough) name derived from `geoid`.

- name:

  County label as returned by the Census Bureau.

- hu_total:

  Total housing units (`B25001_001`).

- hu_occupied:

  Occupied housing units (`B25002_002`).

- hu_vacant:

  Vacant housing units (`B25002_003`).

- tenure_total:

  Occupied housing units, tenure denominator (`B25003_001`).

- tenure_owner:

  Owner-occupied units (`B25003_002`).

- tenure_renter:

  Renter-occupied units (`B25003_003`).

- median_value:

  Median value of owner-occupied housing units, dollars (`B25077_001`).

- median_gross_rent:

  Median gross rent, dollars (`B25064_001`).

- median_year_built:

  Median year structure built (`B25035_001`).

- hu_total_moe, hu_occupied_moe, hu_vacant_moe, tenure_total_moe,
  tenure_owner_moe, tenure_renter_moe, median_value_moe,
  median_gross_rent_moe, median_year_built_moe:

  Margins of error for the corresponding estimates.

- owner_occupied_prop:

  `tenure_owner / tenure_total`. `NA` when `tenure_total == 0`.

- vacancy_rate:

  `hu_vacant / hu_total`. `NA` when `hu_total == 0`.

## Source

US Census Bureau, 2020-2024 American Community Survey 5-year estimates,
tables B25001, B25002, B25003, B25035, B25064, B25077. Retrieved via
[`tidycensus::get_acs()`](https://walker-data.com/tidycensus/reference/get_acs.html).
<https://www.census.gov/programs-surveys/acs>
