# Least squares and QR decomposition

I used least squares to fit lines and curves to data. The example below uses five measurements that drop from 3 to 0.25. I took the log of each measurement, fitted a line and converted the predictions back to the original scale.

![Five observations and the fitted exponential curve](figure.svg)

The last example uses three x values that differ by just a few billionths. I compared the normal equations, NumPy’s `lstsq` and QR decomposition, then checked the largest error for each fit.

[Open the notebook](Least%20Squares%20%26%20QR%20Decomposition.ipynb) · Python, NumPy and Matplotlib
