# SpaceX Falcon 9 First Stage Landing Prediction

Predicting whether a Falcon 9 first stage will land successfully, using launch data collected from the SpaceX API and Wikipedia.

## Why this matters
SpaceX can reuse a booster that lands, which makes a launch much cheaper. If we can predict landing success from launch details (payload mass, orbit, launch site, and so on), we can estimate the cost of a launch before it happens.

## Data
- **SpaceX API:** launch, rocket, launchpad, payload and core details (107 launches collected)
- **Wikipedia:** Falcon 9 launch records, collected by web scraping
- **After cleaning:** 90 Falcon 9 launches and 17 columns, saved as `dataset_part_1.csv`

## What I did
1. **Collected** launch data from the SpaceX API with `requests` and turned the JSON into a table with `pandas`.
2. **Simplified** the data by keeping only launches with one core and one payload, so each launch has exactly one row.
3. **Enriched** each launch by looking up the rocket name, launch site (with longitude and latitude), payload mass and orbit, and core details such as landing outcome.
4. **Filtered** the table to Falcon 9 only, removing the 4 Falcon 1 launches.
5. **Cleaned** missing values by filling `PayloadMass` with the column mean. I kept `None` in `LandingPad` on purpose, because it means the launch had no landing pad.

## A problem I solved
My lookup functions ran twice, so each list held **188** values instead of **94**, which would have broken the table. I found it by checking the length of every list after each step, then reset the lists and ran each function once. The lesson: **check shapes and lengths after every step**, because no error does not mean the code worked.

## Project status
- [x] Data collection with the SpaceX API
- [x] Data collection with web scraping
- [x] Data wrangling and landing labels
- [x] Exploratory data analysis (SQL and visualization)
- [x] Interactive map and dashboard
- [x] Machine learning models and comparison

## Tools
Python, pandas, NumPy, requests, BeautifulSoup, scikit-learn, Plotly, Jupyter

## Repository contents
- `notebooks/`: Jupyter notebooks for each stage
- `data/`: `dataset_part_1.csv` and other saved datasets

## Credit
Built as part of the IBM Data Science Professional Certificate (Coursera). The notebooks are course material, and the analysis and write-ups are my own.
