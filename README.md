# Implementing-A-Dynamic-Pricing-Strategy-like-Uber

A Python-based dynamic pricing project inspired by ride-hailing platforms like Uber. This repository demonstrates how ride prices can be adjusted using demand, supply, and ride characteristics, then modeled with a machine learning regression approach.

## Overview

The notebook builds a simple dynamic pricing workflow that:

- loads ride-pricing data from `dynamic_pricing.csv`
- explores the data with summary statistics and visualizations
- creates demand and supply multipliers from rider/driver counts
- calculates an adjusted ride cost using dynamic pricing logic
- measures ride profitability compared with historical pricing
- trains a `RandomForestRegressor` to predict adjusted ride cost
- provides a helper function for making price predictions from user input

## Dataset

The notebook expects a CSV file named `dynamic_pricing.csv` with columns such as:

- `Number_of_Riders`
- `Number_of_Drivers`
- `Location_Category`
- `Customer_Loyalty_Status`
- `Number_of_Past_Rides`
- `Average_Ratings`
- `Time_of_Booking`
- `Vehicle_Type`
- `Expected_Ride_Duration`
- `Historical_Cost_of_Ride`

## How the pricing logic works

The notebook computes:

- **demand multiplier** from rider volume
- **supply multiplier** from driver availability
- **adjusted ride cost** by scaling the historical ride cost using those multipliers
- **profit percentage** to compare adjusted pricing vs. historical pricing

It also uses visualizations to inspect:

- ride duration vs. historical cost
- ride duration vs. adjusted cost
- cost distribution by vehicle type
- correlation between numeric features
- profitability split between profitable and loss rides

## Machine learning model

A `RandomForestRegressor` is trained using:

- `Number_of_Riders`
- `Number_of_Drivers`
- `Vehicle_Type`
- `Expected_Ride_Duration`

The target variable is `adjusted_ride_cost`.

## Features

- Dynamic pricing simulation using demand/supply signals
- Exploratory data analysis with Plotly
- Correlation heatmap for numeric variables
- Regression-based cost prediction
- Simple prediction helper for user input

## Requirements

Install the required Python packages:

```bash
pip install pandas numpy scikit-learn plotly statsmodels
```

## Usage

1. Clone this repository.
2. Make sure `dynamic_pricing.csv` is available in the project directory.
3. Open `Dynamic_Pricing_Strategy_using_Python.ipynb` in Jupyter Notebook or Google Colab.
4. Run the notebook cells from top to bottom.

## Example prediction

The notebook defines a `predict_price(...)` function that takes:

- number of riders
- number of drivers
- vehicle type (`"Premium"` or `"Economy"`)
- expected ride duration

Example:

```python
predict_price(50, 20, "Premium", 60)
```

## Project structure

- `Dynamic_Pricing_Strategy_using_Python.ipynb` - main notebook
- `dynamic_pricing.csv` - dataset used by the notebook
- `README.md` - project documentation

## Notes

This project is a learning/demo implementation of dynamic pricing. It is not a production pricing engine and does not include real-time market feeds, fairness constraints, or deployment logic.

## License

Add a license here if you plan to publish or reuse the project publicly.
