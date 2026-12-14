# GB Power Forecast Analysis

Python tools for two questions about the GB electricity market, built on Elexon's public BMRS API:

1. **How does the day-ahead indicated imbalance forecast change through the day?** `imbalance_forecast.py` builds a clean per-settlement-period view, then watches for new publications and plots each update against the previous one.
2. **How far were day-ahead wind and solar forecasts from actual generation, and when?** `wind_solar_forecast_error.py` aligns forecast and actual generation by settlement period and summarises the error.

![Indicated imbalance: latest vs previous forecast per settlement period](docs/imbalance_forecast_evolution.png)
*Indicated imbalance per settlement period: previous forecast (small markers) vs latest (large markers), with the move between them.*

| Wind | Solar |
|---|---|
| ![Wind forecast vs actual, 11 Nov 2025](docs/wind_forecast_vs_actual.png) | ![Solar forecast vs actual, 11 Nov 2025](docs/solar_forecast_vs_actual.png) |

*Day-ahead forecast vs actual generation, 11 Nov 2025.*

## Features

- **Clean forecasts:** keeps only the latest published value per settlement period, so each period has exactly one forecast.
- **Live monitoring:** an auto-update loop polls for new forecast publications (default every 30 minutes), with short retries for the delay between publish time and API availability.
- **Forecast error statistics:** mean error, mean absolute error and the worst under- and over-forecast for wind and solar.
- **Interactive charts:** Plotly charts saved as both HTML and PNG.
- **Two ways to run:** from the command line, or interactively in [`walkthrough.ipynb`](walkthrough.ipynb).

## Quick start

```bash
pip install -r requirements.txt

# Indicated imbalance: initial snapshot, then auto-update as new forecasts are published
python imbalance_forecast.py --date 2025-12-07 -o out_imbalance

# Wind & solar: forecast vs actual for one day
python wind_solar_forecast_error.py --date 2025-11-11 -o out_wind_solar
```

The only required parameter is `--date`. `-o` sets the output directory for charts; by default they go to the current working directory.

Running `imbalance_forecast.py` for a date other than today won't produce updates, because it tracks the forecasts for a single date.

## Findings: what forecast errors mean for the system

The forecast error `diff_MW = actual_MW - forecast_MW` tells us whether the system ended up long (more generation than expected) or short (less generation than expected) relative to the day-ahead view.

- **Wind:** there's a clear pattern where actual output is often above the forecast, so the system is frequently longer than planned. National Grid would then have needed extra downward actions, such as turning down thermal units, reducing imports or curtailing wind. That tends to push imbalance prices down, especially in periods that are already well supplied.
- **When wind underperforms the forecast**, the opposite happens: the system is short, more expensive upward balancing actions are needed, and prices are pushed higher, particularly when margins were already tight.
- **Solar:** errors are smaller in absolute MW but concentrated in daylight, including the morning and late-afternoon ramps. If solar comes in below forecast during those ramps, the system margin tightens at exactly the wrong time, so more upward reserve is needed, which again tends to lift prices in those settlement periods.

Overall, these forecast errors shift the system margin up and down. Positive errors generally mean more downward balancing and softer prices, while negative errors during tight conditions are the most problematic: they force costly upward actions and can result in significantly higher imbalance prices.

---

## How it works

### Indicated imbalance (`imbalance_forecast.py`)

#### 1. Data handling and processing

**Goal:** for a given **UTC settlement date** `D`, build a clean local (Europe/Berlin) view of the indicated imbalance forecast, with exactly one value per settlement period, then track how that forecast evolves over time.

**Local day logic (SP 47–48 + 1–46).** For a chosen `date` (settlement date `D` in UTC), the script queries:

- **SP 47–48 from `D-1`**
- **SP 1–46 from `D`**

Once timestamps are converted from UTC to CE(S)T, this is a single local day.

**Fetching.** `fetch_data(date, query_attempt_count=5)` calls
`https://data.elexon.co.uk/bmrs/api/v1/forecast/indicated/day-ahead/evolution` with two requests:

- `settlementDate = D-1, settlementPeriod = [47, 48]`
- `settlementDate = D, settlementPeriod = [1..46]`

Each call sits in a small retry loop (`query_attempt_count`, default 5) with a short delay between attempts, to cope with the rate limits most public APIs impose.

**Response → DataFrame.** `req_to_df(r1, r2)` turns both `response.json()["data"]` payloads into DataFrames and concatenates them into one local day.

**Time conversion (UTC → CE(S)T).** `convert_col_to_cest(df, col_names=["startTime", "publishTime"])` adds a `*_cest` column for each timestamp rather than replacing it, which keeps the original data and makes errors easy to spot:

```python
df[f"{col}_cest"] = pd.to_datetime(df[col], utc=True).dt.tz_convert("Europe/Berlin")
```

**One forecast per settlement period.** The endpoint returns several rows per `(settlementDate, settlementPeriod)`, because the forecast is republished over time. `drop_na_get_final(df)` drops rows with no `indicatedImbalance`, sorts by `publishTime_cest` and keeps the latest version:

```python
df_valid.groupby(["settlementDate", "settlementPeriod"]).tail(1)
```

**Settlement period ordering.** The local day runs `47, 48, 1, 2, ..., 46`. `create_custom_ordering(final_df)` casts `settlementPeriod` to `int`, adds `settlementPeriod_str` for a categorical x-axis, and returns the order as `order_str`.

**Sign.** `imbalance_sign(df)` adds `indicatedImbalance_sign`: `"Positive"` if `indicatedImbalance >= 0`, otherwise `"Negative"`.

#### 2. Single snapshot chart

`plot(df, order_str, output_dir=".")` shows the shape of the imbalance profile across the day, with positive and negative periods clearly distinguished:

- `plotly.express.scatter` with `x = "settlementPeriod_str"`, `y = "indicatedImbalance"`, `color = "indicatedImbalance_sign"`, and `category_orders={"settlementPeriod_str": order_str}` to enforce the 47–48–1..46 order.
- The title shows the latest `publishTime_cest` (how recent the forecast is) and the settlement date.
- Styling is FT-inspired: warm paper background, muted greens and reds, soft grid lines and a serif font.

Saved as `imbalance_<YYYY-MM-DD>.png` (static, via `kaleido`) and `imbalance_<YYYY-MM-DD>.html` (interactive).

#### 3. Forecast evolution chart (`plot_diff`)

`plot_diff(prev_df, new_df, order_str, title_suffix="", output_dir=".")` compares an earlier snapshot (`prev_df`) with a later one (`new_df`). The auto-update loop uses it for every update.

**Merging.** Snapshots can be compared within the same settlement date or across dates (for example, crossing midnight):

- The `indicatedImbalance` columns are renamed `indicatedImbalance_prev` and `indicatedImbalance_new`.
- If both snapshots share one settlement date, they merge on `["settlementDate", "settlementPeriod"]`; otherwise on `["settlementPeriod"]`.
- After merging: `delta = indicatedImbalance_new - indicatedImbalance_prev`, plus the sign of each version.

**Chart elements:**

- **Previous forecast:** small, semi-transparent light-green or light-red markers.
- **Latest forecast:** larger bold green or red markers with a thin outline.
- **Dotted vertical line per settlement period**, from previous to latest: green if the imbalance increased, red otherwise. These lines use `hoverinfo="skip"` so they don't clutter the tooltips.
- `hovermode="closest"`, so each point gets its own tooltip instead of one combined box per x-value.

The title shows the previous and latest publish times; `title_suffix` labels the update cycle (e.g. `"Update 1"`, `"Update 2 (Retry)"`). Saved as `imbalance_diff_<YYYY-MM-DD>_<timestamp>.png` and `.html`.

#### 4. Auto-update loop

```python
auto_update_loop(
    date,
    update_interval_minutes=30,
    retry=True,
    retry_increments=(30, 60, 120),
    output_dir="."
)
```

1. **Initial snapshot:** `full_run_and_plot(...)` fetches the data, builds the per-period forecast, plots it and records the latest `publishTime_cest`.
2. **Expected next update:** `next_expected = prev_max_publish + timedelta(minutes=update_interval_minutes)`.
3. **Countdown:** `countdown_timer(seconds)` prints the time remaining, then checks again at or just after `next_expected`.
4. **Update check:** fetches a new snapshot. If `new_max_publish > prev_max_publish`, it plots the update with `plot_diff` and moves on to the new snapshot.
5. **Retries** (optional, but highly recommended): data may be published on time, but the database behind the public API often lags. In my testing the average delay between `publishTime` and the data being available was 60–180 seconds. If no new data is found and `retry=True`, it waits through `retry_increments` (e.g. 30 s, 60 s, 120 s), fetching after each one. If there's still nothing new, it reports this and waits for the next interval.

#### 5. Command line

```bash
# Single day (UTC settlement date)
python imbalance_forecast.py --date 2025-11-11

# Custom output directory
python imbalance_forecast.py --date 2025-11-11 --output-dir plots/imbalance

# Different update interval
python imbalance_forecast.py --date 2025-11-11 --update-interval-minutes 20
```

- `--date YYYY-MM-DD`: settlement date (UTC) for the local-day view.
- `--update-interval-minutes N`: time between expected forecast updates (default 30).
- `--retry-increments S [S ...]`: retry delays in seconds (default `30 60 120`).
- `--no-retry`: disable the retry sequence.
- `-o, --output-dir PATH`: where to save PNG/HTML charts (created if missing).

---

### Wind & solar: forecast vs actual (`wind_solar_forecast_error.py`)

#### 1. Data handling and processing

**Goal:** for a given local day (Europe/Berlin), compare the **day-ahead forecast** with **actual/estimated generation** for **wind** and **solar**, aligned by settlement period and fuel type.

**Local day:** the same logic as the imbalance script (SP 47–48 from `D-1`, SP 1–46 from `D`), applied to both forecasts and actuals.

**Fetching.** `fetch_wind_solar_forecast(date)` and `fetch_wind_solar_actuals(date)` wrap these endpoints in retry loops:

- Forecast: `https://data.elexon.co.uk/bmrs/api/v1/forecast/generation/wind-and-solar/day-ahead`
- Actuals: `https://data.elexon.co.uk/bmrs/api/v1/generation/actual/per-type/wind-and-solar`

`forecast_req_to_df(r)` and `actuals_req_to_df(r)` turn the `data` payloads into DataFrames.

**Fuel and MW values.** `add_fuel_column(df)` maps `psrType` to `"Wind"` or `"Solar"` and drops everything else. Forecast values become `forecast_MW` and actuals `actual_MW`.

**Aggregation and merge.** `prepare_wind_solar_merged(forecast_df, actuals_df)`:

- converts `startTime` to CE(S)T and makes `settlementPeriod` an integer;
- aggregates both datasets by `["settlementDate", "settlementPeriod", "fuel"]` (summing MW, keeping the earliest `startTime_cest`);
- inner-merges forecast and actuals on those columns;
- calculates `diff_MW = actual_MW - forecast_MW`.

`split_wind_solar(merged_df)` then returns separate wind and solar DataFrames.

#### 2. Forecast vs actual charts

`plot_forecast_vs_actual_with_table(df, fuel_label="Wind", x_axis="settlementPeriod", output_dir=".")` produces one figure per fuel:

- **Top:** forecast (solid line) vs actual (dotted line) generation in MW.
- **Bottom:** a table of settlement period, forecast, actual and the difference, with rows coloured by the sign of the error.
- **X-axis:** settlement period in `[47, 48, 1..46]` order (default), or local time with `x_axis="startTime_cest"`.
- The same FT-inspired palette as the imbalance charts.

Saved as `forecast_vs_actual_<fuel>_<DD_Mon_YYYY>.png` and `.html`.

#### 3. Error summary

`print_forecast_error_summary(df, fuel_label="Wind")` prints, for each fuel:

- **Mean error** of `actual - forecast` (signed).
- **Mean absolute error** (MAE).
- **Maximum under-forecast:** the most positive `diff_MW` (actual above forecast).
- **Maximum over-forecast:** the most negative `diff_MW` (actual below forecast).

```text
Wind mean error (actual - forecast):  -85.3 MW
Wind mean absolute error:            210.4 MW
Wind max under-forecast:             390.2 MW
Wind max over-forecast:             -640.0 MW
```

Together with the charts, these show not just that the forecast was wrong, but **when** and **in which direction** the system was exposed.

#### 4. Command line

```bash
# One local day
python wind_solar_forecast_error.py --date 2025-11-11

# Custom output directory
python wind_solar_forecast_error.py --date 2025-11-11 --output-dir plots/wind_solar

# Local time on the x-axis instead of settlement period
python wind_solar_forecast_error.py --date 2025-11-11 --x-axis startTime_cest
```

- `--date YYYY-MM-DD`: settlement date (UTC); SP 47–48 come from the previous day.
- `--x-axis {settlementPeriod,startTime_cest}`: settlement period or local time on the x-axis.
- `--no-plots`: skip charts and only print the error summary.
- `-o, --output-dir PATH`: where to save PNG/HTML charts (created if missing).

All functions can also be called directly from a notebook; see [`walkthrough.ipynb`](walkthrough.ipynb).

---

## Notes

- **Why CE(S)T?** The analysis was built for a continental European view of the GB day. GB settlement periods are defined in UK local time, which is why a CE(S)T day combines SP 47–48 of the previous settlement date with SP 1–46 of the current one.
- **PNG export** needs `kaleido` (included in `requirements.txt`).
- **Data:** all data comes from Elexon's public BMRS API (`data.elexon.co.uk`) and is subject to Elexon's licence terms. This repository contains code and example charts only, not the data itself.

## Licence

Code released under the [MIT Licence](LICENSE).
