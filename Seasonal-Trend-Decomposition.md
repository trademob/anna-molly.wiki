## Algorithm 

The basic idea of *Seasonal Trend Decomposition* [1] is to filter out seasonality and trend of a time series to evaluate deviations from the expected behaviour. By the use of Locally Weighted Linear Regression (LOESS) Models a time series gets decomposed in a seasonal and a trend part. The remainder is evaluated to define a flag, which reflects the state of the service. 

## Evaluation

### Error Type

`stl_model = stl_seasonal - stl_trend`

* `error_abs =  raw_input - stl_model`
* `error_norm =  error_abs > 0 ? error_abs / raw_input : error_abs / stl_model`

### Error Handling

see [here](Error Handling)


## Configuration

Example: 

```json
{  
    "SeasonalDecomposition": {
        "scheduler_options": {},
        "worker_options": {
            "service1:requests": {
                "metric": "service1.requests.count*",
                "period_length": 5,
                "seasons": 2,
                "interval": 10,
                "error_params": {
                    "error_type": "norm",
                    "error_handling": "tukey",
                    "scaling": 2,
                    "minimal_upper_threshold": 0.1,
                    "minimal_lower_threshold": -0.1,
                }
            },
            "service2:requests": {
                "metric": "service1.requests.count*",
                "period_length": 5,
                "seasons": 2,
                "interval": 10,
                "error_params": {
                    "error_type": "norm",
                    "error_handling": "quantile",
                    "alpha": 0.02
                }
            }
        }
    }
}
```
* **metric** Regex for TimeStamped Metric Values
* **period_length** Number of datapoints within one period (e.g. 12 for monthly recorded datapoints given a period of a year)
* **seasons** Number of Periods one wants to look at (e.g. years of recording)
* **interval** Interval between datapoints in seconds to fill up missing datapoints
* [optional/default: norm] **error_params:error_type** Type of Error (either normalized or absolute)
* [optional/default: tukey] **error_params:error_handling** Error Handling (either Tukey or Quantile method)
* [optional/default: 1.5] **error_params:scaling** IQR Scaling Factor (Tukeys Method only)
* [optional/default: 0.01] **error_params:alpha** Cutoff Percentile (Quantile Method only)
* [optional] **error_params:minimal_lower_threshold** minimum threshold which needs to be fallen below before setting the error flag (both methods)
* [optional] **error_params:minimal_upper_threshold** minimum threshold which has to exceeded before setting the error flag (both methods)


## References

[1] https://stat.ethz.ch/R-manual/R-patched/library/stats/html/stl.html