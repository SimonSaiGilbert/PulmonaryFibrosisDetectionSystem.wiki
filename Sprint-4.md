# Sprint 4
## Writing NN Boilerplate Code

During this sprint, we implemented a system with which we can input our data, both image and categorical, to an arbitrary neural network model. The system handles data input, graph compilation, metric tracking, and model weight saving. 

To set this system up, we one major setback, detailed below.

Fully Convolutional Neural Networks (FCNNs), as used in this project, place no constraint on image size. We counted on this attribute of FCNNs, as we cannot place guarantees on the size of the incoming scan data. We illustrate an FCNN below:
    ![FCNN](https://miro.medium.com/max/3486/0*jIBAjzSynvcV-lvO.png)
Incoming CT Scans can have a varying number of slices, and we want to make use of this information in a meaningful manner. However, TensorFlow does not easily enable passing varying input sizes into models. As an illustrative example, two of the scan inputs to our model have size `(1018, 512, 512)` and `(346, 512, 512)`. TensorFlow requires a tightly packed array input (e.g., numpy array). We cannot concatenate the models on axis 0, as this would mix each patient's data. However, if we expand the dimensionality of the array to `(1, num_slices, 512, 512)`, we can't concatenate on axis 0, as axis 1 does not match. Therefore, we decided to zero-pad our data to the maximum number of slices for each array, so all arrays have size `(1018, 512, 512)`. This is an inefficient solution, as it requires a large amount of memory to store large 3D arrays.

## Correcting for Different Scan Rows and Columns

Earlier in the project we made an assumption that all DICOM CT scans would have the same width and height dimensions. We cropped the images to 512\*512 with this assumption in mind. We know that the number of slices per patient varies. As we learned during the last sprint, unfortunately this was an invalid assumption and led us to crop out valuable information for scans larger than 512\*512. We should have noticed this earlier because the row and column values are attributes of each DICOM file.

To correct for this, we implemented a scaling function using the scikit-image Python library. We now scale each slice of each patient's scan up or down so that the slice size of 512*512 is ready for processing by our network.

## Installing Packages Needed to Process All of the Train Data

During the last sprint, once our processing pipeline was completed, we attempted to run the pipeline on all of the data available in the Kaggle dataset. After processing approximately 1/3 of the available data, the script halted with an error due to a missing package on the SCC.

Using the conda virtual environment we were able to install the necessary dependency, GDCM. GDCM is a C++ library for working with DICOM datasets that can decompress JPEG, JPEG-LS and JPEG 2000 images. It appears that some of our patient data is compressed and required this library.

## The Rest of Our Product

Returning to the aspects of our project other than the processing portion, we wanted to look again at the system block diagram we proposed during Sprint 2.

![System Architecture Diagram](https://raw.githubusercontent.com/shashankmanjunath/ec601-term-project/master/F-PuPS%20Block%20Diagram.png)

In the upcoming sprint, we intend to focus more on the two other blocks of our system, **User Interface** and **Storage**.

During this sprint we explored potential avenues for implementing these blocks, specifically utilizing the AWS infrastructure. Our findings are summarized below. Discussion with the class for ideas and suggestions would be beneficial.

### Storage:

For now we plan to use a shared network drive on the BU SCC for storage of F-PuPS data. This allows us to control access to the data and also to provide access to those who need it. In the case that this product were to be expanded in the future, we explored some AWS solutions that could be used for data storage or a database.

- Amazon S3 (Free Tier - 12 months, 5 GB)
	- Secure, durable, and scalable object storage infrastructure.
- Amazon RDS (Free Tier - 12 months, 750 Hours)
	- Managed Relational Database Service for MySQL, PostgreSQL, MariaDB, Oracle BYOL, or SQL Server.
- AWS Storage Gateway (Free Tier - 100 GB)
	- Hybrid cloud storage with seamless local integration and optimized data transfer.

### User Interface:

We plan to continue using Python for the User Interface for our product. We intend to use the Tkinter Python library to support GUI development. This GUI will be responsible for prompting the user for files and/or patient information and will respond with a prognosis after processing the necessary files.

### Biases in the Data
There are 176 patients unique patients in our training data, and the distribution of their metadata may have some biases in it.
| Avg Num Weeks| % Female | % Male | % Never Smoked  | % Former Smoker | % Currently Smokes |
|--------------|----------|--------|-----------------|-----------------|--------------------|
| 8.8          | 21%      | 79%    | 27.8%           | 67%             | 5.2%               |

Men are more likely to get pulmonary fibrosis than women which explains the sex discrepancy, but this still may bias our findings more towards men (classic). 

The split among the smoking statuses is more interesting. It would make sense that a lot of former smokers are having lung issues which fits with the larger representation of former smokers. Counterintuitively, smokers tend have a higher FVC values than non-smokers which could bias those data, but the significantly lower representation could balance out this bias and add some robustness to our dataset. 

### Correcting for Variable Size in Data
After passing the CT scans through the CNN described above, we plan to unroll those that output and concatenate it with the patients' metadata before feeding that vector through a few fully connected layers to get our FVC predictions. There is some variability to the length of the metadata because of the varying number of weeks for each patient. To compensate for this, we found that the maximum number of weeks of data for a given patient is 10 and implemented some functionality in our data reader to pad the other patients' data with zeros to match this length. 

![](https://github.com/shashankmanjunath/ec601-term-project/blob/SimonSaiGilbert-patch-2/padding_ex.png)

We have yet to see if this produces decent results however because of the memory issues of processing the giant tensors described above.