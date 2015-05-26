## Algorithm 

The basic idea of *Seasonal Trend Decomposition* is to filter out seasonality and trend of a time series to evaluate deviations from the expected behaviour. By the use of Locally Weighted Linear Regression (LOESS) Models a time series gets decomposed in a seasonal and a trend part. The remainder is evaluated to define a flag, which reflects the state of the service. 

## Evaluation

There are three options to define the deviation:

1. ´error =  raw_input - stl_trend - stl_seasonal´


## References

[1] https://stat.ethz.ch/R-manual/R-patched/library/stats/html/stl.html
