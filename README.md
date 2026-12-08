# UK Climate Data Extractor - OpenMeteo (2020–2025)

## Overview

Extracts daily climate data from UK weather stations via the Open-Meteo API and compiles everything into a single CSV file for Tableau and Tableau-prep analysis.

## Files

| File | Description |
| -- | -- |
| `extract_meteostat_uk.ipynb` | Main Jupyter notebook for data extraction |
| `uk_climate_meteostat_2020_2025.csv` | Final compiled climate dataset |
| `weka_uk_climate_meteostat_2020_2025.csv` | Final compiled climate dataset optimzed for Weka |
| `removed_outlier_rows` | CSV with outlier rows separated |
| `cache/` | Raw JSON responses cached per session key |

## Dataset Overview

| Property | Value |
| -- | -- |
| Time Period | 2020-01-01 to 2025-12-31 |
| Total Records | 312,840 |
| Weather Stations | 162 |
| Columns | 23 |

### Columns

| Column | Type | Description |
| -- | -- | -- |
| `session_key` | string | Station ID |
| `city_name` | string | City/town name |
| `country_name` | string | Country name |
| `region_name` | string | Region name |
| `latitude` | numeric | Latitude coordinate |
| `longitude` | numeric | Longitude coordinate |
| `elevation` | numeric | Elevation (m) |
| `timezone` | string | Timezone identifier |
| `date_start` | datetime | Date of observation |
| `date_end` | datetime | Date end |
| `year` | integer | Year |
| `month` | integer | Month |
| `season` | string | Season (Winter/Spring/Summer/Autumn) |
| `temperature_mean` | numeric | Average air temperature (°C) |
| `temperature_min` | numeric | Minimum temperature (°C) |
| `temperature_max` | numeric | Maximum temperature (°C) |
| `rhum` | numeric | Relative humidity (%) |
| `precipitation` | numeric | Total precipitation (mm) |
| `snow_depth` | numeric | Snow depth (cm) |
| `windspeed` | numeric | Wind speed (km/h) |
| `wind_gust` | numeric | Wind gust speed (km/h) |
| `pressure` | numeric | Atmospheric pressure (hPa) |
| `sunshine_duration` | numeric | Sunshine duration |
| `cldc` | numeric | Cloud cover (%) |

### Region Distribution

| Region | Records |
| -- | -- |
| ENG | 197,001 |
| SCT | 74,774 |
| WLS | 24,343 |
| NIR | 12,725 |
| JE | 3,997 |

### Season Distribution

| Season | Records |
| -- | -- |
| Winter | 77,329 |
| Spring | 78,201 |
| Summer | 78,615 |
| Autumn | 78,695 |

## How to Run

### Prerequisites

- Python 3.x
- Jupyter Notebook
- Required Python packages:

```bash
pip install requests pandas
```

### Running the Notebook

1. Open `extract_meteostat_uk.ipynb` in Jupyter Notebook
2. Run all cells in order:
   - Step 1: Setup & Configuration
   - Step 2: API Helper Functions
   - Step 3: Fetch UK Stations
   - Step 4: Fetch Daily Climate Data Per Station
   - Step 5: Compile Climate DataFrame
   - Step 6: Add Station Metadata
   - Step 7: Final Compile & Save

The script will automatically cache station data to avoid re-downloading on subsequent runs.

## Output Files

### `uk_climate_meteostat_2020_2025.csv`

The main compiled dataset with all stations, dates, and weather variables.

### `cache/meteostat_uk/`

Raw JSON responses cached per session key to avoid redundant API calls.

## Tableau Usage

Numeric columns are stored as strings in the CSV so Tableau treats them as Dimensions rather than Measures. To use them as measures in Tableau:

1. Right-click the field → Change Data Type → Number
2. Or use calculated fields with `FLOAT()` conversion

## Weka Usage

For Weka compatibility:

- Use `weka_uk_climate_meteostat_2020_2025.csv` if available Or convert numeric columns from string to numeric in Weka using StringToNumeric filter
- Set `season` as the class attribute for classification tasks

## Data Quality Notes

- 8 stations failed to return data during extraction (IDs: 03547, 03562, 03596, 03891, 03895, 03903, 03924, EGPD0, EGPT0, EGRI0, EGSD0, EGUH0, EGVI0, EGVT0, EGXN0)
- Some stations have missing values in `precipitation`, `snow_depth`, `windspeed`, `wind_gust`, `pressure`, `sunshine_duration`, `cldc`
- Sunshine duration has ~64% missing values
- Temperature data is approximately 99% complete

## Notes

- Raw JSON responses are cached under `cache/` so you can re-run without re-downloading everything
- The `cache/` folder contains one JSON file per session key
- Years covered: 2020–2025 (6 years of daily data)
