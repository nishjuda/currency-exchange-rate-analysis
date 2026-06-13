## Additional Economic Indicators Analysis

To better understand the drivers of exchange-rate movements, additional macroeconomic and commodity-related datasets were incorporated into the analysis, including:

- Gold prices
- Crude oil prices
- Repo rates
- Consumer Price Index (CPI)

The objective was to evaluate whether these external factors improved predictive performance and exhibited meaningful relationships with exchange-rate fluctuations.

### Key Observations

- Gold and oil prices showed limited direct predictive influence on short-term exchange-rate movements within the available dataset.
- Economic indicators such as Repo Rate and CPI were available only at monthly frequencies, resulting in significantly fewer observations compared to daily exchange-rate data.
- The mismatch in temporal granularity limited the effectiveness of these variables for machine learning models.
- Lag-based exchange-rate features consistently demonstrated the strongest predictive power.
- Historical exchange-rate values and rolling-window statistics contributed more to model performance than the external macroeconomic indicators considered.

### Conclusion

The analysis suggested that short-term exchange-rate forecasting was driven primarily by the currency's own historical behavior. Lag features and rolling statistics provided the most useful information, while the additional macroeconomic indicators contributed only marginal improvements due to data frequency limitations.