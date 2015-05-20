## Algorithm 

The basic idea of *Seasonal Trend Decomposition* is to filter out seasonality and trend of a time series to evaluate deviations from the expected behaviour. By the use of Locally Weighted Linear Regression (LOESS) Models a time series gets decomposed in a seasonal and a trend part and additionally into a remainder [1]. This remainder gets evaluated to define a binary output, which reflects the state of the service. 

## References

[1] https://stat.ethz.ch/R-manual/R-patched/library/stats/html/stl.html
