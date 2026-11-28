# Predicting House Prices with Linear Regression

**Track:** Data Analytics | **Level 2 - Predicting House Prices with Linear Regression**
**Intern:** Mansi Devganiya | Oasis Infobyte SIP

## Project Overview
This project builds a Linear Regression model that predicts house values from location, house age, number of rooms and income. It covers exploratory data analysis, feature discussion, missing value handling, one-hot encoding, model evaluation, residual analysis, coefficient analysis and a comparison with Ridge and Lasso regression.

## Dataset
- **Source:** California Housing Prices (census block data, widely used for regression)
- **Size:** 20,640 records, 10 columns
- **Target:** `median_house_value`
- **Features:** longitude, latitude, housing_median_age, total_rooms, total_bedrooms, population, households, median_income and ocean_proximity (categorical)
- **Note:** each row is a census block (an area), not a single house, so all values are averages or totals for that block. The house value is capped at 500,001 (965 blocks), so the real prices of the most expensive blocks are higher than recorded.

## Tools Used
Python, pandas, numpy, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## Steps
1. Exploratory data analysis: null check, descriptive statistics, distribution of the target, house value by ocean proximity and by location
2. Correlation heatmap and feature selection discussion
3. 80/20 train/test split (16,512 training and 4,128 test rows)
4. Missing values: 207 missing `total_bedrooms` values filled with the median of the training data
5. One-hot encoding of `ocean_proximity` (12 features in total)
6. Linear Regression with standardised features, evaluated with MSE, RMSE, MAE and R2
7. Actual vs predicted plot and residual analysis
8. Coefficient analysis
9. Bonus: comparison with Ridge and Lasso regression

## Results

| Metric | Linear Regression (test set) |
|---|---|
| R2 | 0.6381 |
| RMSE | 68,697 |
| MAE | 49,708 |
| MSE | 4,719,210,018 |

Training R2 is 0.6472, so the model does not overfit. 62.4% of predictions are within 50,000 of the actual value.

| Model | RMSE | MAE | R2 |
|---|---|---|---|
| Linear Regression | 68,696.5 | 49,707.6 | 0.6381 |
| Ridge (alpha=1) | 68,696.5 | 49,706.9 | 0.6381 |
| Lasso (alpha=100) | 68,717.1 | 49,711.4 | 0.6379 |

## Key Insights
- **Median income is the strongest predictor** of house value (correlation 0.69, and the largest coefficient: +73,870 per standard deviation).
- **Location matters:** inland blocks are much cheaper (median 108,500) than blocks near the ocean (214,850 to 233,800), and the price falls as we move north and east.
- Rooms, bedrooms, population and households are strongly correlated with each other (0.86 to 0.98), so their individual coefficients are unreliable (multicollinearity).
- Ridge and Lasso do not improve the result, because the model is not overfitting. The limit comes from the model being too simple to capture non-linear location effects.

## Limitations
- The target is capped at 500,001, so expensive blocks are predicted poorly, and the residuals grow with the predicted value.
- Predictions are for areas and not for individual houses.
- The model predicted a negative price in 8 cases, which is impossible for a real price.

## Possible Improvements
Create new features (for example rooms per household), try models that capture non-linear patterns such as Random Forest or Gradient Boosting, and treat the capped values separately.

## Screenshots
![Target Distribution](screenshots/target_distribution.png)
![House Values by Location](screenshots/location_map.png)
![Correlation Heatmap](screenshots/correlation_heatmap.png)
![Actual vs Predicted and Residuals](screenshots/actual_vs_predicted_residuals.png)
![Coefficients](screenshots/coefficients.png)

## Files
- `house_price_prediction.ipynb`: full notebook with code, charts and explanations
- `house_prices.csv`: the dataset used

## How to Run
1. Download this folder.
2. Install the libraries: `pip install pandas numpy matplotlib seaborn scikit-learn jupyter`
3. Open `house_price_prediction.ipynb` and run all cells. The CSV file must stay in the same folder as the notebook.
