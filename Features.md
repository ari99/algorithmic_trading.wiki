
[Download Historical Data](#download-historical-data)

[Create Features](#create-features)
* [Feature Correlation](#feature-correlation)
* [Flipped Features](#flipped-features)


[Create Model](#create-model)
* [AWS Sagemaker](#aws-sagemaker)

[Check Model Performance](#check-model-performance)

[Randomized Significance Checks](#randomized-significance-checks)
* [Random Portfolios](#random-portfolios)
* [Monte Carlo Check](#monte-carlo-check)
* [Whites Reality Checks](#whites-reality-check)

[Machine Learning Model Performance Statistics](#machine-learning-model-performance-statistics)
* [Machine learning Statistics](#machine-learning-statistics)
* [Visualize model](#visualize-model)


[Backtest Performance Statistics](#backtest-performance-statistics)


# Features


## Download Historical Data
**Download historical data from Polygon**

https://github.com/ari99/algorithmic_trading/tree/main/1_download_data

## Create features

Uses a series of historical data and over 100 technical indicators as features.

https://github.com/ari99/algorithmic_trading/tree/main/2_data_prepare
https://github.com/ari99/algorithmic_trading/tree/main/3_make_model/rnn/1_prepare_returns

### Feature Correlation
Check Spearman correlation of features:

https://github.com/ari99/algorithmic_trading/blob/main/2_data_prepare/services/correlationMaker.py

### Flipped Features

Also create flipped data and features to compare performance of algo with normal data:
https://github.com/ari99/algorithmic_trading/blob/main/2_data_prepare/flipped_test_data.ipynb

![flipped](https://github.com/ari99/algorithmic_trading/assets/20653996/9e615c72-b4e8-41cd-a1a3-3290dec41074)



## Create Model
**Create RNN model from features:**

https://github.com/ari99/algorithmic_trading/tree/main/3_make_model

### AWS Sagemaker
Creating the model on AWS Sagemaker:

https://github.com/ari99/algorithmic_trading/tree/main/3_make_model/rnn/3_create_models/sagemaker


## Check Model Performance 

Uses backtest verification techniques such as Whites Reality Check and Monte Carlo to test the statistical significance of the backtest result. Generates thousands of backtests using VectorBT.

https://github.com/ari99/algorithmic_trading/tree/main/4_test_model

See what prediction values from the model we should use to trigger a long or short order:

https://github.com/ari99/algorithmic_trading/blob/main/4_test_model/1_compare_long_short_mins.ipynb

![Screen Shot 2023-09-04 at 4 31 37 PM](https://github.com/ari99/algorithmic_trading/assets/20653996/b69053f6-89b9-4b63-b161-598e13521310)

## Randomized Significance Checks

https://github.com/ari99/algorithmic_trading/blob/main/4_test_model/3_random_checks.ipynb

### Random Portfolios
**Compare performance with random portfolios**


![random1](https://github.com/ari99/algorithmic_trading/assets/20653996/17f4562c-8245-4604-85e1-050840a161cc)

### Monte Carlo Check
**Monte Carlo check for statistical significance of backtest results**

![random2](https://github.com/ari99/algorithmic_trading/assets/20653996/a49f43b3-1e67-4268-9456-a500253409a7)

### Whites Reality Check
**White's Reality check for statistical significance of backtest results**

![random3](https://github.com/ari99/algorithmic_trading/assets/20653996/0e859381-b45f-44a7-960d-c7f4f4288d4f)



## Machine Learning Model Performance Statistics

### Machine learning Statistics

https://github.com/ari99/algorithmic_trading/tree/main/5_model_ml_stats

![modelstats1](https://github.com/ari99/algorithmic_trading/assets/20653996/fbc2d5e4-8818-47d2-a550-f5eb73c220f5)

![Screen Shot 2023-09-04 at 4 44 07 PM](https://github.com/ari99/algorithmic_trading/assets/20653996/8f2ea3ec-2903-4faa-92a4-6f5214d25382)

### Visualize model

https://github.com/ari99/algorithmic_trading/blob/main/5_model_ml_stats/visualize_model.ipynb

![model_plot copy](https://github.com/ari99/algorithmic_trading/assets/20653996/d0f6042e-6a37-4226-972b-6c6aab109b34)


## Backtest Performance Statistics

https://github.com/ari99/algorithmic_trading/tree/main/6_model_bt_stats

![Screen Shot 2023-09-04 at 4 33 45 PM](https://github.com/ari99/algorithmic_trading/assets/20653996/24f795e5-6cac-4238-97cf-e5ad803f6a1d)


![Screen Shot 2023-09-04 at 4 33 54 PM](https://github.com/ari99/algorithmic_trading/assets/20653996/eeb8b23a-f083-4b01-b070-0e63eb62f627)


![Screen Shot 2023-09-04 at 4 34 48 PM](https://github.com/ari99/algorithmic_trading/assets/20653996/51e3b1f1-baca-432d-a64a-ed13abceaf70)




## Paper trade using Alpaca

https://github.com/ari99/algorithmic_trading/tree/main/4_test_model/paper
