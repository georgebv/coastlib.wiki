# General description
EVA is a class that takes time series and provides tools which assist with threshold selection, extreme values extraction, distribution fitting, goodness of fit statistics, and plotting the EVA results (histograms, return value plots). It takes a pandas DataFrame `df` with index as datetime and values in the first column or a specified column passed as `EVA(df, col='column')`.

# Using the module
## Loading the data
Create an EVA class instance by passing `eve = EVA(df, col='Spd', handle_nans=True)`, where:
* `df` is the DataFrame
* `col` is the column name (if not  passed - takes first column)
* `handle_nans` specifies if NaN or missing values are handled (removed). False by default (assumes that the DataFrame provided is clean)

## Selecting threshold (if using the Peaks Over Threshold (POT) method)
Several threshold selection assistance tools are available:
* Mean Residual Life Plot: run `eve.pot_residuals(u=np.arange(1, 20, 1), decluster=True, r=24, save_path=None, name='_DATA_SOURCE_')`, where:
    * `u` is the list of thresholds to plot
    * `decluster` indicates if declustering is preformed (run method is used)
    * `r` is the run length (in hours)
    * `save_path` and `name` are used to save the plot as *.png
* Parameter Stability Plot
* Empirical Threshold Selection Methods