## Algorithm 

The basic idea of *Seasonal Trend Decomposition* [1] is to filter out seasonality and trend of a time series to evaluate deviations from the expected behaviour. By the use of Locally Weighted Linear Regression (LOESS) Models a time series gets decomposed in a seasonal and a trend part. The remainder is evaluated to define a flag, which reflects the state of the service. 

## Evaluation

### Error Type

* **stl** `error =  raw_input - stl_seasonal - stl_trend`
* **median** `error =  raw_input - stl_seasonal - median(raw_input)`
* **norm** `error =  (raw_input - stl_seasonal - stl_trend) / (stl_seasonal + stl_trend)`

### Error Handling

*Quantile Method*

Based on the free parameter `alpha`, the anomaly flag gets set according
* `input < quantile(alpha/2) => flag = -1`
* `input > quantile(1 - alpha/2) => flag = 1` 

where `alpha/2` defines the upper and lower cutoff value (e.g. `alpha=0.02` leads to anomalies if the error is above the 99% and below the 1% quantile)

*Tukeys Method*

Similar to the Plugin itself, the 25th and 75th quantiles of the error distribution are calculated and the flag gets set according
* `input < quantile_25 - iqr_scaling * iqr => flag = -1`
* `input > quantile_75 + iqr_scaling * iqr => flag = 1`

where `iqr_scaling` is a free choosable parameter (default: `iqr_scaling = 1.5`)


## Configuration

Example: 

```json
{  
    "SeasonalDecomposition": {
        "scheduler_options": {},
        "worker_options": {
            "service1:requests": {
                "metric": "service1.requests.count",
                "period_length": 5,
                "seasons": 2,
                "error_type": "norm",
                "default": 0,
                "error_handling": "tukey",
                "error_params": {
                    "scaling": 2,
                    "min_th_up": 0.1,
                    "min_th_low": -0.1,
                }
            }
        }
    }
}
```
* **metric** Regex for TimeStamped Metric Values
* **period_length** Number of datapoints within one Period (e.g. 12 for monthly recorded datapoints)
* **seasons** Number of Periods one wants to look at (e.g. years of recording for monthly data)
* **error_type** Type of Error (see above)
* **default** used default value for missing datapoints 
* **error_type** Error Handling (see above)
* **error_params:iqr_scaling** IQR Scaling Factor (Tukeys Method only)
* **error_params:alpha** Cutoff Percentage (Quantile Method only)
* [optional] **error_params:min_th_low** minimum threshold which has to be fallen below before setting the error flag (both methods)
* [optional] **error_params:min_th_up** minimum threshold which has to exceeded before setting the error flag (both methods)


## References

[1] https://stat.ethz.ch/R-manual/R-patched/library/stats/html/stl.html