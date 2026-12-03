# SpaceX Falcon 9 First Stage Landing Prediction

Capstone project of the IBM Data Science Professional Certificate (Coursera).
The goal is to predict whether the Falcon 9 first stage will land successfully, which tells us whether the booster
can be reused and therefore how much a launch costs (SpaceX advertises 62 M$, other providers 165 M$ and more).

## Notebooks (`notebooks/`)

| # | Notebook | What it does |
|---|----------|--------------|
| 1 | [Data collection with the SpaceX API](notebooks/1-data-collection-spacex-api.ipynb) | REST calls to the SpaceX API, JSON to DataFrame, Falcon 9 filter, missing values |
| 2 | [Data collection by web scraping](notebooks/2-data-collection-webscraping.ipynb) | Scrapes the Falcon 9 launch table from Wikipedia with BeautifulSoup |
| 3 | [Data wrangling](notebooks/3-data-wrangling.ipynb) | Launch counts per site and orbit, builds the 0/1 landing `Class` label |
| 4 | [EDA with SQL](notebooks/4-eda-with-sql.ipynb) | 10 SQL queries on the launch records (SQLite) |
| 5 | [EDA with data visualization](notebooks/5-eda-with-data-visualization.ipynb) | Matplotlib / Seaborn charts and feature engineering (one-hot encoding) |
| 6 | [Interactive map with Folium](notebooks/6-interactive-map-folium.ipynb) | Launch sites, success/failure markers, distances to coast, railway and city |
| 6b | [Folium lab, template completed](notebooks/6b-interactive-map-folium-template-completed.ipynb) | Same lab, a second fully executed version |
| 7 | [Predictive analysis (classification)](notebooks/7-predictive-analysis-classification.ipynb) | Logistic regression, SVM, decision tree and KNN tuned with `GridSearchCV` |

## Dashboard (`dashboard/`)

Plotly Dash app with a launch-site dropdown, a success pie chart, a payload range slider and a payload vs. outcome scatter plot.

```bash
pip install "dash<3" plotly pandas
cd dashboard
python spacex_dash_app.py   # then open http://127.0.0.1:8050
```

## Results in short

* 90 Falcon 9 launches; about 66.7 % successful landings.
* Best test accuracy: 83.3 % (logistic regression, SVM and KNN tie), decision tree 77.8 %. The test set has only 18 samples.
