# When does the least squares solver matter?

Two regression models can fit the same observations almost equally well and still disagree about the coefficients. I wanted to see when the way we solve the equations makes that difference worse.

I compared the normal equations, classical and modified Gram–Schmidt, Householder QR and NumPy’s `lstsq`. I varied the noise and made the columns of the input matrix increasingly similar.

## What I found

The normal equations were fast on smaller examples but lost accuracy as the columns became nearly dependent. Householder QR held up better. The most useful comparison was to look at the error in the coefficients alongside the residuals. A small residual alone can hide a poor estimate.

## Explore the notebook

Open the Jupyter notebook with NumPy, SciPy, pandas and Matplotlib. Start with the full-rank example, then compare the same methods on the ill-conditioned cases. Look at how closely the columns of Q stay perpendicular as the problem gets harder.
