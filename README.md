# Least squares and QR decomposition

I used least squares to fit lines and curves to data. The example below uses five measurements that drop from 3 to 0.25. I took the log of each measurement, fitted a line and converted the predictions back to the original scale.

![Five observations and the fitted exponential curve](figure.svg)

The last example uses three x values that differ by just a few billionths. I compared the normal equations, NumPy’s `lstsq` and QR decomposition, then checked the largest error for each fit.

[Open the notebook](Least%20Squares%20%26%20QR%20Decomposition.ipynb) · Python, NumPy and Matplotlib

## Why this approach?

When the inputs are nearly identical, forming the normal equations can magnify rounding errors. QR lets me solve the least-squares problem without forming that product. I use NumPy’s least-squares solver as a reference.

## Run the notebook

Use Python 3.12 in a fresh virtual environment.

```sh
git clone https://github.com/aknurrk/Least-Squares-and-QR-Decomposition.git
cd Least-Squares-and-QR-Decomposition
python -m pip install jupyterlab numpy matplotlib
python -m jupyterlab "Least Squares & QR Decomposition.ipynb"
```

Run the cells in order. The examples generate their inputs. Compare the three maximum errors in the last cell. With some numerical libraries the normal equations can be singular for the nearly identical inputs.
