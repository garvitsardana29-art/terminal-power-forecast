# EUROGATE Reefer Peak-Load Forecasting

Machine-learning solution developed for the **EUROGATE Reefer Peak Load Challenge** to forecast the combined electrical load of connected reefer containers at terminal level.

The project treats the task as a strict **24-hour-ahead forecasting problem**: predictions for a target hour use only information that would realistically have been available at least 24 hours earlier.

## Project Overview

For every target hour, the system predicts:

* `pred_power_kw` — expected reefer power demand
* `pred_p90_kw` — conservative upper estimate for high-load risk

The final forecasting solution combines:

* **XGBoost Regression**
* **Ridge Regression**
* time-series feature engineering
* operational reefer-container data
* historical load information
* calendar features
* forward-chaining / time-based validation

The final model blend uses:

* **40% XGBoost**
* **60% Ridge Regression**

## Validation Results

On the locally available public January validation block, the final strict model achieved:

| Metric           |        Result |
| ---------------- | ------------: |
| Overall MAE      | **61.013 kW** |
| Peak-load MAE    | **26.726 kW** |
| P90 Pinball Loss |    **23.059** |
| P90 Coverage     |      **100%** |
| Combined Score   |    **43.136** |

These are local validation results. The organizer's official evaluation may differ because additional private evaluation data can be used.

## Why the Forecast Matters

Reefer containers require continuous electrical power, and their combined demand can create substantial load peaks at a terminal.

A reliable day-ahead forecast can help operators identify likely high-load periods before they occur and potentially support downstream decisions such as:

* peak-load management
* battery or energy-storage scheduling
* operational load shifting
* electrical-capacity planning
* energy-cost optimization

The project forecasts electricity demand; it does not directly control terminal equipment. Any financial savings therefore depend on how the forecasts are integrated into operational systems.

## Project Workflow

The project consists of five main stages:

1. Transform container-level operational data into an hourly terminal-level dataset.
2. Generate leakage-safe historical, calendar and operational features.
3. Train and compare forecasting models.
4. Validate candidate models using time-based validation.
5. Generate the final forecast and optionally present or rerun it through the demo/API.

## Repository Structure

### Main Forecasting Pipeline

* [step1_build_hourly_terminal_dataset.py](step1_build_hourly_terminal_dataset.py)
* [strict_day_ahead_blend_submission.py](strict_day_ahead_blend_submission.py)

### Final Prediction Output

* [predictions_strict_day_ahead_blend.csv](predictions_strict_day_ahead_blend.csv)

### Prepared Datasets

* [hourly_terminal_dataset.csv](hourly_terminal_dataset.csv)
* [hourly_weather_dataset.csv](hourly_weather_dataset.csv)

### Documentation

* [approach.md](approach.md) — detailed methodology, features, validation and model selection
* [REEFER_PEAK_LOAD_CHALLENGE.md](REEFER_PEAK_LOAD_CHALLENGE.md) — challenge description
* [REEFER_DATA_COLUMNS.md](REEFER_DATA_COLUMNS.md) — data-column documentation
* [STEP_BY_STEP.md](STEP_BY_STEP.md) — workflow notes
* [START_HERE.md](START_HERE.md) — short project introduction

### Demo & API

* [backend_api.py](backend_api.py)
* [demo/index.html](demo/index.html) — main demonstration interface
* [demo/rerun.html](demo/rerun.html) — rerun interface
* [demo/app.js](demo/app.js)
* [demo/rerun.js](demo/rerun.js)
* [demo/styles.css](demo/styles.css)

## Data Preparation

The original operational data is provided at **container level**, while the prediction target is the total reefer electrical load of the terminal for each hour.

The first stage therefore aggregates many individual reefer observations into one terminal-level observation per hour.

The preprocessing is implemented in [step1_build_hourly_terminal_dataset.py](step1_build_hourly_terminal_dataset.py).

It produces [hourly_terminal_dataset.csv](hourly_terminal_dataset.csv), containing information such as:

* total terminal electrical load
* number of active reefer containers
* ambient temperature
* reefer setpoint information
* return and supply temperatures
* frozen, chilled and warm container counts
* stack-tier information
* hardware mix
* customer-distribution information

Weather information is also available through [hourly_weather_dataset.csv](hourly_weather_dataset.csv).

## Feature Engineering

The forecasting model is designed to respect the 24-hour-ahead requirement.

For a target hour, only information available 24 hours earlier or before is used.

Important historical load features include:

* 24-hour lag
* 48-hour lag
* 72-hour lag
* 168-hour lag
* rolling load statistics
* previous daily and weekly behaviour

Additional features include:

* hour of day
* day of week
* weekend indicators
* lagged operational terminal characteristics
* selected interactions between operational variables

Cyclical time representations are used for hour-of-day and day-of-week features so that recurring time patterns can be represented naturally.

More details are documented in [approach.md](approach.md).

## Final Model

Different forecasting approaches were evaluated during development.

The final selected solution combines two models.

### XGBoost

XGBoost is used to capture nonlinear relationships and interactions between historical and operational variables.

### Ridge Regression

Ridge Regression provides a more stable linear component and complements the nonlinear XGBoost model.

The final prediction uses:

**40% XGBoost + 60% Ridge Regression**

The implementation is available in [strict_day_ahead_blend_submission.py](strict_day_ahead_blend_submission.py).

## Validation Strategy

Because this is a time-series forecasting task, randomly mixing past and future observations during validation could produce unrealistic performance estimates.

The project therefore uses **forward-chaining / time-based validation**.

For the final model-selection process:

* training uses earlier historical observations
* validation uses later observations
* model selection is performed chronologically
* features for target hour `t` use information from `t-24h` or earlier

This helps reduce future-data leakage and better represents the real day-ahead forecasting scenario.

The complete methodology is described in [approach.md](approach.md).

## Reproducing the Forecast

Clone the repository:

```bash
git clone https://github.com/garvitsardana29-art/eurogate-reefer-forecast.git
```

Enter the repository:

```bash
cd eurogate-reefer-forecast
```

Run the terminal-data preparation:

```bash
python3 step1_build_hourly_terminal_dataset.py
```

Then run the final forecasting model:

```bash
python3 strict_day_ahead_blend_submission.py
```

The resulting forecast can be found in:

[predictions_strict_day_ahead_blend.csv](predictions_strict_day_ahead_blend.csv)

If you use a Python virtual environment, activate that environment first and then run the same commands with its Python interpreter.

## Demo UI

The repository contains a browser-based interface for presenting the project and forecast results.

The main interface is available in [demo/index.html](demo/index.html).

From the repository root, start a local web server:

```bash
python3 -m http.server 8000
```

Then open:

http://localhost:8000/demo/

The demo's supporting files are:

* [demo/app.js](demo/app.js)
* [demo/styles.css](demo/styles.css)

## Rerun Interface

A separate rerun interface is available in [demo/rerun.html](demo/rerun.html).

Its JavaScript logic is contained in [demo/rerun.js](demo/rerun.js).

This interface works together with the project's backend API to support rerunning the forecasting workflow with new compatible input data.

## Backend Upload API

The backend implementation is available in [backend_api.py](backend_api.py).

To run the FastAPI backend from the repository root:

```bash
python3 -m uvicorn backend_api:app --host 0.0.0.0 --port 8000
```

The upload workflow can accept challenge inputs such as:

* `reefer_release.zip`
* `wetterdaten.zip`
* `target_timestamps.csv`

and generate a new forecast output.

The generated prediction follows the same format as [predictions_strict_day_ahead_blend.csv](predictions_strict_day_ahead_blend.csv).

## Use of AI Tools

AI tools were used as **development assistance** during the project.

They supported tasks including:

* brainstorming possible features
* structuring parts of the forecasting pipeline
* drafting and revising code
* analysing experimental results
* supporting technical documentation

The actual forecasts were **not generated by a generative AI text model**.

The final results come from executed machine-learning models, time-series experiments and validation on the project data.

## Contributors

* **Garvit Sardana** — [@garvitsardana29-art](https://github.com/garvitsardana29-art)
* **Pradeep Singh Bhati** — [@lightgonemad](https://github.com/lightgonemad)

The hackathon project was developed collaboratively, including work performed on a shared development machine.

Because much of the project work was committed using the same local Git/GitHub configuration, the repository's historical commit authorship does **not fully represent the individual contributions of all team members**.

## Repository Notes

Large or local-only development files are intentionally excluded from the public repository, including items such as:

* original challenge archives
* local Python virtual environments
* temporary experiment outputs
* debugging files

The repository retains the main forecasting scripts, prepared datasets, selected prediction output, documentation, API and demonstration components needed to understand the final solution.

## Further Technical Details

For a more detailed explanation of:

* data aggregation
* feature engineering
* model selection
* leakage prevention
* validation
* P90 calibration
* limitations
* AI-assisted development

see [approach.md](approach.md).
