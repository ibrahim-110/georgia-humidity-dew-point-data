# Humidity and dew point by month and hour at 14 Georgia stations, 1991-2020 normals

Average temperature, dew point and relative humidity for 14 weather stations across Georgia, worked out from NOAA's hourly climate normals. It also shows the months when outdoor air, cooled to 75°F, would sit at or above 60% relative humidity, the level EPA says indoor humidity should stay below to limit mold.

Atlanta table with notes for homeowners: [Georgia humidity by month and indoor mold risk](https://moldremediationnewnanga.com/research/georgia-humidity-by-month-mold-risk)

## Main figures

| Station | July average dew point | July air at 75°F | Months at or over 60% at 75°F |
|---|---|---|---|
| Rome | 68.7°F | 80.9% | June to September |
| Athens | 68.9°F | 81.3% | June to September |
| Atlanta, Hartsfield-Jackson | 68.4°F | 80.0% | June to September |
| Atlanta, Fulton County Airport | 68.6°F | 80.5% | June to September |
| Augusta | 70.7°F | 86.4% | June to September |
| Macon | 70.4°F | 85.6% | June to September |
| Columbus | 69.8°F | 83.8% | June to September |
| Warner Robins, Robins AFB | 70.9°F | 87.1% | May to September |
| Fort Benning, Lawson Field | 71.4°F | 88.6% | May to September |
| Albany | 71.6°F | 89.1% | May to September |
| Valdosta | 72.2°F | 91.0% | May to September |
| Savannah | 72.4°F | 91.7% | May to September |
| Savannah, Hunter Field | 73.2°F | 94.1% | May to September |
| Brunswick | 73.6°F | 95.3% | May to October |

- All 14 stations are at or over 60% from June through September.
- The season is longest on the coast: six months at Brunswick against four in Atlanta, Athens and Rome.
- Warner Robins only just reaches the line in May (60.1%), so treat it as borderline.

## Files

**data/humidity-by-month.csv** (168 rows, one per station and month)

| Column | Meaning |
|---|---|
| station_id, station | NOAA station ID and a short name |
| region | North, Central or South. Our own label, for sorting |
| avg_temp_F, avg_dew_point_F | Average of the hourly normals for the month |
| avg_rh_pct, rh_6am_pct, rh_3pm_pct | Average outdoor relative humidity: all hours, 6 a.m. and 3 p.m. |
| rh_at_75F_pct, rh_at_70F_pct | Relative humidity if air at the average dew point were brought to 75°F or 70°F. Over 100 means water would condense before the air got that cool |
| at_or_over_60_at_75F | yes or no |

**data/humidity-by-hour.csv** (4,032 rows): average temperature, dew point and relative humidity by station, month and hour (0 to 23).

**data/stations.csv** (14 rows): location, elevation, years of data behind the normals, and first and last month at or over 60%.

## Method

Source: NOAA NCEI U.S. Climate Normals 1991-2020, hourly, by station, downloaded on December 26, 2026. Hours are local standard time, so add one hour for daylight saving time.

Relative humidity was worked out for each hour from the normal temperature and normal dew point with the Magnus formula (constants 17.625 and 243.04°C), then averaged. The 75°F and 70°F columns use the month's average dew point and assume no water is added or removed.

NOAA lists 15 Georgia stations with hourly normals. Moody Air Force Base is left out because 326 of its 8,760 hours have no dew point or temperature normal; Valdosta Regional Airport covers the same area. Six missing hours at Brunswick were skipped.

## Limits

- These are averages over 30 years or, at some stations, fewer (24 at the least). They are not a forecast.
- The 75°F column compares months and places. It does not predict the humidity in a particular house, where air conditioning, cooking, showers and leaks all matter.
- Relative humidity worked out from average temperature and average dew point can differ a little from an average of observed relative humidity.
- NOAA and EPA have not reviewed this analysis.

## Sources

- NOAA National Centers for Environmental Information, [U.S. Climate Normals](https://www.ncei.noaa.gov/products/land-based-station/us-climate-normals), hourly 1991-2020, [station files](https://www.ncei.noaa.gov/data/normals-hourly/1991-2020/access/)
- US EPA, [A Brief Guide to Mold, Moisture and Your Home](https://www.epa.gov/mold/brief-guide-mold-moisture-and-your-home) (keep indoor humidity below 60%, ideally 30% to 50%)

The files are also archived on Zenodo: [doi.org/10.5281/zenodo.25650556](https://doi.org/10.5281/zenodo.25650556)

## License and who made this

The tables are shared under CC BY 4.0. The normals are NOAA data; please credit NOAA for them.

Compiled by Newnan Mold Remediation, moldremediationnewnanga.com. It is a referral service that connects callers with independent local mold remediation companies and may be paid for calls. It is not a contractor, a weather service or a government office.
