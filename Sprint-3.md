## Clean Up Segmentation Code

We worked to modify/adapt the original authors segmentation code to work cleanly with our image data. This involved removing the calls to unnecessary functions, shortening the code, and making it more readable for the format of our image data.

## Remove Image Border

We worked to remove the image border that resulted from the initial segmentation pass though the model. To eliminate the border, we multiplied the input image (to the model) with the results (from the model). Because the input image contains a clear region outside of the scan, we were able to threshold in this region and thereby remove it from the output images. An example of this processing is shown below:

### Initial input to the model:

![initial image](https://github.com/shashankmanjunath/ec601-term-project/blob/jhellman/segmentation/segmentation/processed_data/my_data_test%5B10%5D.png)

### Direct output from the model:

![output from model](https://github.com/shashankmanjunath/ec601-term-project/blob/jhellman/segmentation/segmentation/output/my_results%5B10%5D.png)

### Results from post-processing to remove background

![post-processed to remove background](https://github.com/shashankmanjunath/ec601-term-project/blob/jhellman/segmentation/segmentation/output/my_processed_results%5B10%5D.png)

## Evaluate Model on All Data

We developed a pipeline to manage processing of all data provided to us by the Kaggle competition. The pipeline looks as follows:

### *DICOM file* --> **Pre-process** --> *numpy array* --> **Process with BCDU-Net** --> *numpy array* --> **Post-process** --> *numpy array*

The final *numpy array* is ready available for further processing, such as feature extraction. The final results are saved according to *Patient ID* so that it can be matched with categorical data in our future sprints. It was revealing to see the data from several patients processed through the pipeline. Although the data on the first patient was quite good, various artifacts result from the different images from different patients. Some significant differences arise from the number of slices, slice thickness, and overall zoom/skew of the scan.

Our dataset is made up of a separate test and train dataset. The test dataset includes five patients. The result of our pipeline on those five patients in shown below. The *relative* speed of the GIFs is based upon the number of slices in each scan.

### Patient #1:

![patient #1](https://github.com/shashankmanjunath/ec601-term-project/blob/jhellman/segmentation/segmentation/test_patient_gifs/ID00419637202311204720264.gif)

### Patient #2:

![patient #2](https://github.com/shashankmanjunath/ec601-term-project/blob/jhellman/segmentation/segmentation/test_patient_gifs/ID00421637202311550012437.gif)

### Patient #3:

![patient #3](https://github.com/shashankmanjunath/ec601-term-project/blob/jhellman/segmentation/segmentation/test_patient_gifs/ID00422637202311677017371.gif)

### Patient #4:

![patient #4](https://github.com/shashankmanjunath/ec601-term-project/blob/jhellman/segmentation/segmentation/test_patient_gifs/ID00423637202312137826377.gif)

### Patient #5:

![patient #5](https://github.com/shashankmanjunath/ec601-term-project/blob/jhellman/segmentation/segmentation/test_patient_gifs/ID00426637202313170790466.gif)

## Feature Extraction

We decided that lung volume would be a good initial feature to extract once we were able to accurately segment the lungs. We implemented code to sum the lung segmentation maps that additionally interacts with the DICOM metadata to calculate lung volume. Specifically, the code uses the CT scanner reported pixel height and width, as well as configured slice thickness to calculate the size of each voxel in the scan. An accurate volume can then be calculated using the entire 3D image. An example is shown below.


![](https://github.com/shashankmanjunath/ec601-term-project/blob/smanjunath/sprint_4/feature_extraction/test.png?raw=true)

The reported volume for this particular slice is 84244.007 mm^3. This is inaccurate, as it includes the masked outer portions of the scan slice. We require more robust removal of the area outside the scan in order to report accurate lung volumes.

## Gaussian Process Based Model

During this sprint, we additionally worked on a model based entirely on the categorical data. We chose to use a Gaussian process based model to do this.  

Gaussian processes are advantageous to our task of FVC prediction since they provide an accurate confidence interval on the given data, which is critical to Laplace Log Likelihood calculation.  

We use a standard Radial Basis Function (RBF) kernel in our Gaussian process model, and fit it to the training data. While we were able to achieve a reasonable Laplace log likelihood metric on the training data (-7.084), we are unable to achieve a reasonable metric on the testing data (-11.058). This indicates that, while some signal is present in the categorical training data, we require the lung CT scan image data in order to make further accurate predictions. However, we must qualify this statement against the extremely simple RBF kernel we used - results can potentially be improved with some kernel engineering. We present the predicted test data parameters, predicted FVC, confidence interval, and true FVC in the table below.

| Age | Sex  | Smoking Status | Weeks Post-Scan | True FVC | Predicted FVC | Confidence interval |
| --- | ---  | ---            | ---             | ---      | ---           | ---                 |
| 73 | Male | Ex-Smoker | 6 | 2475 | 3020 | 2.42 |
| 68 | Male | Ex-Smoker | 15 | 2739 | 2739 | 0.027 |
| 73 | Male | Ex-Smoker | 6 | 2475 | 1930 | 2.42 |
| 72 | Male | Ex-Smoker | 17 | 2784.5 | 3294 | 2.72 |
| 73 | Male | Never Smoked | 0 | 2925 | 2925 | 0.029 |

## Incorporating Patient Metadata
In addition to each patient having a CT scan, they also have metadata from multiple doctors' visits. An example of this data is shown below.

![](https://github.com/shashankmanjunath/ec601-term-project/blob/SimonSaiGilbert-patch-1/csvpic.png)

We had to do some processing on this data to allow it to allow certain values to be read into the neural network as a numerical value. Furthermore, each patient can have a variable number of variable number of visits, so we needed an efficient way to read in the csv data. We wrote a function which loads in all the patients' data into a nested dictionary which can be easily fed into a neural network.

A proposed future architecture would be to take the output of our CNN and feed it through a few fully connected layers as shown below.

![](https://github.com/shashankmanjunath/ec601-term-project/blob/SimonSaiGilbert-patch-2/CNN_to_fc_diagram.jpg)

We could concatenate the .csv data encoded into a one-hot (or some other encoding) and have the fully connected layers learn the features alongside the segmented lung scan. There are other possibilities such as adding the .csv data at some point in the CNN, but the logistics of that are less clear.

## Looking ahead...Sprint 4

Tasks we will tackle:
* Resolve cropping issues for different size scans (see example above from Patient #2)
* Remove area outside of imaging volume for accurate lung volume calculations
* Complete integration of patient metadata