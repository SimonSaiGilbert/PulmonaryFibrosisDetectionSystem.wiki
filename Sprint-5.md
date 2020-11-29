# Model Training
## Data Loading

In our previous sprint, we identified an issue with scan sizes. In particular, our scan sizes of `(depth, 512, 512)` were too large for the GPUs we could access, and led to out-of-memory errors. Furthermore, the `depth` dimension was frequently extremely inconsistent in size, with some images having depths of several hundred scans, while others had depths of a dozen scans or less. In order to mitigate this data size and inconsistency issue, we implemented padding and rescaling operations to create consistent `(128, 64, 64)` scans. Our data resizing functionality implements the following logic

1. Resample height and width dimensions to `(64, 64)`
2. If depth dimension is less than 128, we zero-pad it to 128
3. If depth dimension is larger than 128, we resample it to 128

This provides us with a consistent array size on which to apply our downstream FVC prediction techniques.

## Loss Function

Prediction of FVC, rather than being the more standard classification type problem typically solved using neural network based techniques, is a regression problem. 

# Results