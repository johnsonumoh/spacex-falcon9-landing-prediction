# SpaceX Falcon 9 First Stage Landing Prediction

Predicting whether a Falcon 9 first stage will land successfully, using launch data collected from the SpaceX API and Wikipedia.

## Why this matters

SpaceX can reuse a booster that lands, which makes a launch much cheaper. If we can predict landing success from launch details (payload mass, orbit, launch site, and so on), we can estimate the cost of a launch before it happens.

## Key results

- **Success rate:** 60 of 90 launches landed (67%). That is the "always predict landing" baseline a model has to beat.
- **Over time:** the yearly success rate was 0% until 2013, then rose to about 90% in 2019.
- **Best site:** `KSC LC-39A` had the highest success rate (77% on 13 launches).
- **Models:** four tuned models (Logistic Regression, SVM, Decision Tree, KNN) all scored **83.3%** on the test set (15 of 18), with the same 3 false positives.

## Data

- **SpaceX API:** launch, rocket, launchpad, payload and core details (107 launches collected)
- **Wikipedia:** Falcon 9 launch records, collected by web scraping (121 rows, 11 columns)
- **After cleaning:** 90 Falcon 9 launches, saved as `dataset_part_1.csv`, then labeled with a `Class` column (1 = landed, 0 = did not land) in `dataset_part_2.csv`

## What I did

1. **Data collection (API):** collected launch data with `requests`, turned the JSON into a table with `pandas`, kept only Falcon 9 launches, and filled missing `PayloadMass` values with the column mean. I kept `None` in `LandingPad` on purpose, because it means the launch had no landing pad.
2. **Data collection (web scraping):** scraped the Wikipedia launch table with `BeautifulSoup` into a DataFrame of 121 rows and 11 columns.
3. **Data wrangling:** counted launches per site, orbit and landing outcome, then built the `Class` label (60 landed, 30 did not).
4. **EDA with SQL:** answered 10 questions with SQLite, such as total NASA (CRS) payload mass (45,596 kg), average payload for F9 v1.1 boosters (about 2,535 kg), and the date of the first successful ground pad landing (2015-12-22).
5. **EDA with visualization (Plotly):** charts of flight number, payload and orbit against landing outcome, a success rate by orbit and by year, and one-hot encoded features (90 rows, 83 columns).
6. **Interactive map (Folium):** marked every launch site, colored launches by success or failure, and measured distances from `CCAFS SLC-40`: highway 0.58 km, coast 0.87 km, railway 1.28 km, nearest city 19.68 km.
7. **Dashboard (Plotly Dash):** a dropdown to pick a launch site, a success pie chart, and a payload slider with a scatter chart.
8. **Machine learning:** scaled the features (split first, then fit the scaler on the training rows only), tuned four models with `GridSearchCV` (cv = 10), and compared them on a held-out test set.

## Model comparison

| Model | CV accuracy | Test accuracy |
|---|---|---|
| Logistic Regression | 0.846 | 0.833 |
| SVM | 0.848 | 0.833 |
| KNN | 0.848 | 0.833 |
| Decision Tree | 0.875 | 0.833 |

The Decision Tree had the highest CV score, but it was the best of 324 settings and fell back to the same test score as the others. With only 18 test rows, one wrong prediction moves the score by 5.6 points, so I do not call any model clearly best. Every model caught only 3 of the 6 launches that did not land.

## Problems I solved

- **Doubled lists:** my lookup functions ran twice, so each list held 188 values instead of 94. I found it by checking the length of every list after each step.
- **HTTP 403 and 429:** `requests` was blocked by Wikipedia. Passing `headers` fixed the 403, and an honest, descriptive `User-Agent` fixed the 429.
- **Silent bugs:** one variable was appended to every column without an error, and a link-less table cell crashed the scraper. I fixed both by checking `len()` and `.shape` after every step.
- **Deprecated setting:** `max_features='auto'` made half of the Decision Tree search fail with only a warning. I removed it.

The lesson: no error does not mean the code worked.

## Known issues

- In the scraped table, `Payload mass` shows `0` where Wikipedia had no value. These should become `NaN` before any average is taken.
- `CCAFS LC-40` and `CCAFS SLC-40` are the same place under two names, so per-site success rates are split between them.

## Project status

- [x] Data collection with the SpaceX API
- [x] Data collection with web scraping
- [x] Data wrangling and landing labels
- [x] Exploratory data analysis (SQL and visualization)
- [x] Interactive map (Folium)
- [x] Interactive dashboard (Plotly Dash)
- [x] Machine learning models and comparison

## Tools

Python, pandas, NumPy, requests, BeautifulSoup, SQLite, Folium, Plotly, Dash, scikit-learn, Jupyter

## Repository contents

- `Data_collection.ipynb`: SpaceX API data collection
- `Web_scraping.ipynb`: Wikipedia scraping
- `Data_Wrangling.ipynb`: landing labels
- `_Complete the EDA with SQL.ipynb`: 10 SQL questions
- `EDA with Visualization Lab.ipynb`: charts and feature engineering
- `Interactive Visual Analytics with Folium lab.ipynb`: launch site map
- `Complete the Machine Learning Prediction lab.ipynb`: models and comparison
- `spacex-dash-app.py`: Plotly Dash dashboard
- `spacex_launch_dash.csv`: data for the dashboard
- `requirements.txt`: packages for the dashboard
- `dataset_part_1.csv`, `dataset_part_2.csv`, `dataset_part_3.csv`, `spacex_web_scraped.csv`: saved datasets
- `launch_sites_map.html`: the Folium map (open it in a browser)

## Running the Plotly Dash dashboard

1. Install the packages:

   ```bash
   pip install -r requirements.txt
   ```

2. Run the app (keep `spacex_launch_dash.csv` in the same folder):

   ```bash
   python spacex-dash-app.py
   ```

3. Open [http://127.0.0.1:8050](http://127.0.0.1:8050) in your browser.

## Credit

Built as part of the IBM Data Science Professional Certificate (Coursera). The notebooks are course material, and the analysis and write-ups are my own.