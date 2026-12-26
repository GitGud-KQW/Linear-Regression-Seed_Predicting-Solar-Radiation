# Deploying Solar Power into the Electric Grid

Solar producers must commit to a power supply one day ahead, and pay when actual generation differs from that commitment. This notebook predicts solar radiation from day-ahead weather forecasts, then measures what better predictions are worth in profit.

## Key results

| Model | Features | Train R² | Test OSR² | Test MAE (kW/m²) | Test RMSE (kW/m²) |
|---|---|---|---|---|---|
| Model 0 | Radiation forecast only | 0.443 | 0.430 | 0.191 | 0.234 |
| Model 1 | + temperature, humidity, wind, cloud cover | 0.460 | 0.446 | 0.187 | 0.231 |
| Model 2 | + hour and month (one-hot encoded) | 0.735 | 0.729 | 0.121 | 0.161 |

| Bidding strategy | Annualized profit (test set) |
|---|---|
| Bid the Model 0 prediction | $1.396M |
| Bid the Model 2 prediction | $1.691M (about 21% more than Model 0) |
| Bid 625 kW below the Model 2 prediction | $1.733M (a further 2.5%) |

- **Time matters most.** Adding hour and month improves accuracy far more than adding the other weather variables.
- **Bidding below the forecast pays.** A shortfall costs $0.05/kWh, while a surplus costs only $0.03/kWh in lost revenue.

## Files

| File | Description |
|---|---|
| `Linear Regression Seed_Electric Grid.ipynb` | The notebook this README describes |
| `15.071_Lecture2.ipynb` | Lecture 2 notebook |
| `df_full.csv` | Full dataset (8,461 rows) |
| `df_train.csv` | Training set (6,768 rows) |
| `df_test.csv` | Test set (1,693 rows) |
| `requirements.txt` | Python dependencies |

## Setup

The notebook was last saved with Python 3.13. From this folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Open the notebook in VS Code or Jupyter, and select the `.venv` environment as the kernel. JupyterLab is not in `requirements.txt`, so install it separately if you need it.

### Set the working directory first

The first code cell looks for a parent folder containing both `HW/` and `Lectures/`, and raises `Course folder not found` if there isn't one. If your folders are arranged differently, replace that cell with:

```python
import os
print("Working directory:", os.getcwd())
```

This works when the notebook runs from the folder that holds the CSV files, which is the usual default. If the printed path is different, call `os.chdir()` with the correct folder. Then run the remaining cells in order.

## Data

Half-hourly daytime observations from the Fukushima Generating Station, April 2, 2021 to January 31, 2022, collected in collaboration with Mitsubishi Corporation. All weather variables are day-ahead forecasts.

| Column | Description | Unit |
|---|---|---|
| `datetime` | Timestamp | |
| `gen_actual_kW` | Actual power generation | kW |
| `rad_actual` | Actual solar radiation (**target**) | kW/m² |
| `rad_forecast` | Forecast solar radiation | kW/m² |
| `temp` | Forecast temperature | °C |
| `humidity` | Forecast relative humidity | % |
| `wind_u` | Forecast east-west wind | m/s |
| `wind_v` | Forecast north-south wind | m/s |
| `cloud_cover` | Forecast cloud cover | % |
| `month` | Month of observation | |
| `hour` | Hour of observation | |

## Notebook walkthrough

1. **Explore the data:** compare forecasts with actual radiation, then plot distributions and relationships.
2. **Build the models:** fit three ordinary least squares regressions on the training set.
3. **Assess the models:** compare R², OSR², MAE and RMSE. OSR² is the out-of-sample R², measured against the training-set mean.
4. **Estimate the cost impact:** convert radiation into generation with a second regression (R² = 0.987), then simulate profit.
5. **Optimize the bid:** choose a fixed bid offset on the training set and evaluate it on the test set.

The profit simulation uses these prices:

| Parameter | $/kWh |
|---|---|
| Contract price, up to the committed quantity | 0.15 |
| Price for excess generation | 0.12 |
| Production cost | 0.08 |
| Under-supply penalty | 0.05 |

## Limitations

- **Random split:** training and test observations are mixed in time. A split by date would better reflect forecasting the future.
- **Annualized profit:** test-set totals are multiplied by six, but the data has no February or March observations.
- **Simplified economics:** the simulation leaves out real-time demand, supply dynamics and other market factors.
