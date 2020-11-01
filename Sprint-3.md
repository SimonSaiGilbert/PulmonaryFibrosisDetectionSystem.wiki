## Clean Up Segmentation Code

We worked to modify/adapt the original authors segmentation code to work cleanly with our image data. This involved removing the calls to unnecessary functions, shortening the code, and making it more readable for the format of our image data.

## Remove Image Border

TBD - Jake

## Evaluate Model on All Data

TBD - Jake

## Feature Extraction

We decided that lung volume would be a good initial feature to extract once we were able to accurately segment the lungs. We implemented code to sum the lung segmentation maps that additionally interacts with the DICOM metadata to calculate lung volume. Specifically, the code uses the CT scanner bore size and configured slice thickness to calculate an accurate lung volume using the entire 3D image.

## Gaussian Process Based Model

During this sprint, we additionally worked on a model based entirely on the categorical data. We chose to use a Gaussian process based model to do this.  

Gaussian processes are advantageous to our task of FVC prediction since they provide an accurate confidence interval on the given data, which is critical to Laplace Log Likelihood calculation.  

We use a standard Radial Basis Function (RBF) kernel in our Gaussian process model, and fit it to the training data. While we were able to achieve a reasonable Laplace log likelihood metric on the training data (-7.084), we are unable to achieve a reasonable metric on the testing data (-11.058). This indicates that, while some signal is present in the categorical training data, we require the lung CT scan image data in order to make further accurate predictions.


Gaussian processes are advantageous to our task of FVC prediction since they allow us to <insert>. Additionally, they provide an accurate confidence interval on the given data, which is critical to accurate Laplace Log Likelihood calculation.

## Incorporating Patient Metadata
In addition to each patient having a CT scan, they also have metadata from multiple doctors' visits. An example of this data is shown b
