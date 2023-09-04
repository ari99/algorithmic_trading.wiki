
[Download Historical Data](#download-historical-data)

[Create Features](#create-features)
* [Feature Correlation](#feature-correlation)
* [Flipped Features](#flipped-features)


[Create Model](#create-model)
* [AWS Sagemaker](#aws-sagemaker)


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


### Check Machine Learning Model Performance Statistics

https://github.com/ari99/algorithmic_trading/tree/main/5_model_ml_stats

### Check Backtest Performance Statistics

https://github.com/ari99/algorithmic_trading/tree/main/6_model_bt_stats

### Paper trade using Alpaca

https://github.com/ari99/algorithmic_trading/tree/main/4_test_model/paper
