## Algorithm

To detect outliers within a distribution of data points, a method based on [1] is used. By subtracting the 1st Quantile `Q1` from the 3rd Quantile `Q3` we get a robust statistics called *Inter Quartile Range (IQR)*. A value `y` of this distribution is then considered as an outlier, if either `y > Q3 + k*IQR` or `y < Q1 - k*IQR` is given. The free parameter `k` is typically set to 1.5, but can be chosen freely to set the sensitivity of detection.


## Evaluation

## Configuration

```json
{  
    "TukeysFilter": {
        "service1:cpu_avg": {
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
```
* **metric** Regex for TimeStamped Metric Values
* **period_length** Number of datapoints within one Period (e.g. 12 for monthly recorded datapoints)
* **seasons** Number of Periods one wants to look at (e.g. years of recording for monthly data)
* **error_type** Type of Error (see above)
* **default** used default value for missing datapoints 
* **error_type** Error Handling (see above)

## Use Cases

Comparison of Instance Level Metrics within a service group to identify e.g. memory leaks or deviations from the "norm". 

## References

[1] John Tukey, Exploratory Data Analysis, Addison-Wesley, 1977, pp. 43-44. 