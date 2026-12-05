# Tehran Apartment Price Prediction

A small data science project: I explore apartment listings in Tehran and predict prices from the
area, age, number of rooms, floor and neighbourhood, using Linear Regression and Random Forest.

The whole analysis is in one notebook: [`tehran_housing_price_prediction.ipynb`](tehran_housing_price_prediction.ipynb).

## The interesting part: a problem in the data

The price column mixes scales that are exactly **10 times apart**, even inside one neighbourhood.
That is why the raw histogram of price per m² has many humps instead of one:

![Raw price per m2](images/price_per_m2_raw.png)

I fixed it by comparing every listing with the normal price level of its neighbourhood:
prices that are 10x (or more) too high are divided by the right power of 10, and prices that are 10x (or more) too low are dropped.
After the fix there is one hump, and the neighbourhood ranking makes sense (Zaferanieh and Saadat Abad are the most expensive):

![Clean price per m2](images/price_per_m2_clean.png)
![Price by neighbourhood](images/price_by_neighbourhood.png)

## Results

| Model | R² (price) | R² (log price) |
|---|---|---|
| Linear Regression | 0.76 | 0.62 |
| Random Forest | 0.77 | 0.63 |

Scores are from 5-fold cross-validation. The area of the apartment is by far the most important feature.

![Predicted vs actual](images/predicted_vs_actual.png)

## Limitations

* The fix removes about half of the data: 831 rows become 405.
* Many neighbourhoods have only a few listings.
* I do not know where the data comes from or what the price unit is.
* The predictions are rough guesses, not a real valuation.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```

Then open `tehran_housing_price_prediction.ipynb` and run all cells.

## Files

```
data/listings_raw.csv                      the original data
tehran_housing_price_prediction.ipynb      cleaning, charts and models
images/                                    charts used in this README
requirements.txt                           Python packages
```
