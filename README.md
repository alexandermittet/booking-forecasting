# Padel court bookings: what ten days of data can and cannot say

A group project with Marcus Rasmussen, spring 2024, on the way towards demand forecasting and dynamic pricing for a fixed-capacity venue. It is an exploration of a small, hand-collected dataset. It is not a forecasting system.

## What the data says

Ten days (27 March to 22 April 2024) of half-hourly bookings from the public online calendar of a Copenhagen padel centre, transcribed by hand. For each slot: coverage (share of courts booked), posted price, and revenue (`y` = coverage x price).

- Weekdays: coverage about 0.6 to 0.8 during working hours, peaking at roughly 0.9 to 1.0 from about 16:00 to 21:00, then falling after 21:00.
- Weekends: courts close to fully booked from about 10:00 to 21:00.
- The venue already used time-of-day price tiers, and they are visible in the data.

![Mean coverage and normalised price over a day](plots/mean_1_day_coverage_with_price.png)

![Mean weekday coverage](plots/mean_weekday_coverage.png)

![Mean weekend coverage](plots/mean_weekend_coverage.png)

## What it cannot say

- **No price experiment.** Prices were only observed, never changed, so the data does not show how demand responds to price.
- **Small sample.** Ten days contain only a couple of weekend days, so treat the weekday and weekend curves as descriptive.
- **The forecast is flat.** A Facebook Prophet model on the half-hourly revenue series, with no yearly or daily seasonality to learn from, gives essentially a flat trend with wide uncertainty bands. No accuracy claims are made.

## Reproduce

```bash
pip install pandas openpyxl prophet seaborn matplotlib scikit-learn scipy jupyter
jupyter notebook fbprophet.ipynb
```

Flags in the first cells of `fbprophet.ipynb` (`plot2d`, `plot3d`, `train`, `boxplotting`) select what runs. Set `train = True` to fit Prophet. `presentation_plots.ipynb` regenerates `plots/`. No requirements file is included.

```
COURT_BOOKINGS2.xlsx        half-hourly coverage, price, revenue (360 rows)
fbprophet.ipynb             exploration, density and box plots, Prophet forecast
presentation_plots.ipynb    plots for the presentation
court.ipynb                 early scratch notebook
plots/                      coverage plots
```

Python, pandas, seaborn, matplotlib, scikit-learn, Prophet (used, not built).
