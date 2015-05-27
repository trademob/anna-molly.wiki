## Algorithm 

The basic idea of *Seasonal Trend Decomposition* is to filter out seasonality and trend of a time series to evaluate deviations from the expected behaviour. By the use of Locally Weighted Linear Regression (LOESS) Models a time series gets decomposed in a seasonal and a trend part. The remainder is evaluated to define a flag, which reflects the state of the service. 

## Evaluation

There are three options to define the type of deviation:
* *stl* `error =  raw_input - stl_seasonal - stl_trend`
* *median* `error =  raw_input - stl_seasonal - median(raw_input)`
* *norm* `error =  (raw_input - stl_seasonal - stl_trend) / (stl_seasonal + stl_trend)`

For the evaluation of the error, there are two options: 

*Quantile Method*
Based on the free parameter `alpha`, the anomaly flag gets set according:
* if `input < quantile(alpha/2) => flag = -1`
* if `input > quantile(1 - alpha/2) => flag = 1` 

*Tukeys Outlier Filter*

Similar to the Plugin itself, the 25th and 75th quantiles of the error distribution are calculated and 
* `input < quantile_25 + iqr_scaling * iqr => flag = -1`
* `input > quantile_75 + iqr_scaling * iqr => flag = 1`

where `iqr_scaling` is a free choosable parameter (default: `iqr_scaling = 1.5`)





## References

[1] https://stat.ethz.ch/R-manual/R-patched/library/stats/html/stl.html