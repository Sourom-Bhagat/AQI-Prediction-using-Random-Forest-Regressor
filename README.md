# WB014 — PM2.5 AQI Exploratory Analysis & Forecasting

End-to-end air quality analysis and next-day Air Quality Index (AQI) forecasting for monitoring station **WB014**. The pipeline computes the daily PM2.5 AQI sub-index using the Indian National Air Quality Index (NAQI / CPCB) breakpoints and evaluates forecasting models on a strict chronological holdout set.

## Repository Structure

| File | Description |
| :--- | :--- |
| `WB014_EDA.ipynb` | Exploratory data analysis of `WB014_Cleaned.xlsx`, 24-hour rolling PM2.5 AQI calculation, multi-year daily time-series visualization, and hourly/monthly distributions. |
| `WB014_Modeling.ipynb` | Feature engineering (lagged AQI, same-day weather summaries, cyclical calendar features) and next-day AQI (`Target_Tomorrow_AQI`) modeling comparing Naive Persistence, Linear Regression, and Random Forest Regressor. |
| `WB014_Evaluation.ipynb` | Comprehensive out-of-sample model evaluation using **RMSE**, **MAE**, **$R^2$**, and **MASE** (Mean Absolute Scaled Error) with comparative visualizations. |
| `WB014_Cleaned.xlsx` | Cleaned hourly air quality and meteorological dataset for station WB014 (originally sourced from Kaggle). |
| `requirements.txt` | Python dependencies required to run the notebooks. |

## Dataset

The cleaned dataset (`WB014_Cleaned.xlsx`) is derived from air quality and meteorological records originally sourced from **Kaggle** for station **WB014**.

## Methodology Highlights

- **Target Construction:** AQI is derived from the 24-hour rolling mean of PM2.5 (`min_periods=16`) and linearly interpolated across official Indian CPCB PM2.5 breakpoint bands (PM2.5 sub-index).
- **Feature Engineering:** Each row represents the end of day $t$, using same-day weather means (temperature, wind speed, humidity, solar radiation), autoregressive AQI lags ($t-1, t-2, t-3, t-7, t-14$), 7-day and 14-day moving averages, and cyclical sine/cosine month encodings.
- **Chronological Split:** Uses an 80% / 20% time-ordered train/test split without random shuffling to prevent future data leakage.
- **Models & Metrics:** Compares Naive Persistence (baseline), Linear Regression, and Random Forest Regressor using RMSE, MAE, $R^2$, and MASE.

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/wb014-aqi-forecasting.git
   cd wb014-aqi-forecasting
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebooks**
   Open and execute the notebooks in order using JupyterLab, Jupyter Notebook, or VS Code:
   1. `WB014_EDA.ipynb`
   2. `WB014_Modeling.ipynb`
   3. `WB014_Evaluation.ipynb`
