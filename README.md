# New York City Traffic Collision Analysis

What can more than 600,000 crash records tell us about road safety? This project explores crashes in New York City from January 2020 to February 2026, forecasts monthly crashes, and tests whether models can predict fatal crashes and injuries.

**Tools:** Python (pandas, scikit-learn, XGBoost, statsmodels, pmdarima), Matplotlib, Seaborn

## What we found

- **Driver distraction is the most common known cause.** It was recorded in about 25% of crashes. Another 25% had no cause specified.
- **Crashes follow the seasons.** They usually fall in January and February and rise again in spring.
- **Brooklyn and Queens have the most recorded crashes,** although the borough is missing for many records.
- **Fatal crashes are very rare:** about 1 in 400.

![Bar chart of the ten most common crash causes](images/crash-causes.png)

![Line chart of monthly crashes, with a sharp drop in early 2020](images/monthly-crashes.png)

## Results

### 1. Forecasting monthly crashes

A seasonal model (SARIMAX) follows the yearly pattern better than a basic ARIMA model, which missed it.

![Forecast of monthly crashes for the next 12 months](images/crash-forecast.png)

### 2. Predicting fatal crashes

Tested on 114,169 crashes, of which 280 were fatal:

| Model | Fatal crashes found (recall) | AUC |
|---|---|---|
| Logistic regression | 0% | 0.783 |
| Logistic regression, balanced | 70% | 0.788 |
| Logistic regression, balanced with SMOTE | 70% | 0.782 |
| XGBoost | 3% | 0.817 |
| **XGBoost, tuned and balanced** | **71%** | **0.820** |

**The best model is not ready for real use.** It found 200 of the 280 fatal crashes, but it also flagged 27,475 crashes that were not fatal. Fewer than 1 in 100 of its warnings were correct.

The first model shows why accuracy can mislead: it was more than 99% accurate but did not find a single fatal crash.

### 3. Predicting the number of injuries

This did not work well. The best model explained only about 6% of the differences between crashes (R² = 0.057). Weather, traffic volume and road design are not in the data, and they probably matter.

## How it works

1. **Clean:** remove columns with more than 50% missing values, label other missing categories as "Unknown", and drop rows without a location.
2. **Prepare:** group rare categories and create time features.
3. **Model:** split the data 80/20 for the prediction models, and use 2021 onward for the monthly forecast.
4. **Evaluate:** compare recall and AUC for fatal crashes, and RMSE and R² for injuries.

## Run it yourself

1. Download [Motor Vehicle Collisions - Crashes](https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Crashes/h9gi-nx95) from NYC Open Data as a CSV. Keep crashes from January 1, 2020 onward.
2. Put the file in the same folder as the notebook, and update the file name in the second code cell.
3. Run `pip install -r requirements.txt`, then open `nyc_traffic_collision_analysis.ipynb`.

The city updates this data often, so your numbers may be slightly different.

## Limitations

- The forecast was not tested on months the model had not seen, so its accuracy is unknown.
- The day-of-week feature needs a fix. It divides by 6 instead of 7, so the models treat Monday and Sunday as the same day.
- The fatal crash model uses the number of people injured, which is only known after the crash.

## My role

This was a four-person group project at the University of Niagara Falls Canada (2026).
**My contribution:** I helped decide what to analyze and planned the steps. I used AI tools to help write, review and debug code, and to suggest charts.
