# Data dictionary: Chicago beach water quality (real public data, snapshot 2026-12-02)

Source: City of Chicago Data Portal, published by the Chicago Park District.
Refresh with `tools/fetch_beach_data.py`. The answer key (`tools/verify_beach_findings.py`) matches this snapshot.

## beach_lab_data.csv (34,967 rows) — https://data.cityofchicago.org/d/2ivx-z93u
| column | meaning |
|---|---|
| dna_test_id | ID of the DNA (qPCR) test |
| dna_sample_timestamp | when the DNA sample was taken |
| beach | beach name (missing values appear as the text "NA") |
| dna_sample_1_reading, dna_sample_2_reading | replicate readings, enterococci CCE per 100 mL |
| dna_reading_mean | geometric mean of the replicates. **Advisory if > 1000 CCE** |
| culture_test_id | ID of the culture test |
| culture_sample_1_timestamp | when the culture sample was taken |
| culture_sample_1_reading, culture_sample_2_reading | E. coli CFU per 100 mL |
| culture_reading_mean | geometric mean of the replicates. **Advisory if > 235 CFU**. Readings of 2419.6 are the test's upper limit ("at least") |
| culture_note | free-text note (empty in this pull) |
| latitude, longitude | beach location |

## weather_daily.csv (9,266 rows) — https://data.cityofchicago.org/d/k7hf-8y75
Hourly station readings aggregated to one row per station per day.
| column | meaning |
|---|---|
| station_name | Foster, Oak Street, or 63rd Street weather station |
| date | calendar day |
| rain_mm | sum of hourly interval rain (mm) |
| max_air_temp_c | daily max air temperature (°C) |
| mean_wind_speed_ms | mean wind speed (m/s) |
| n_readings | hourly readings that day (24 = complete) |

## beach_ecoli_predictions.csv (11,385 rows) — https://data.cityofchicago.org/d/xvsz-3xcj
| column | meaning |
|---|---|
| beach_name | beach |
| date | day predicted |
| prediction_source | "DNA Model" |
| predicted_level | the city's experimental model's predicted level |
