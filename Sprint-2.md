## Sprint 1 Migration

We transferred the Sprint 1 presentation to this Github Wiki and intend to use the Wiki for all sprint documentation moving forward.

## Dataset

The Kaggle OSIC Pulmonary Fibrosis dataset was downloaded and is stored on non-backed up disk space on the BU SCC.

Once connected to the SCC, the data can be found here: */projectnb/ECE601/F-PuPS/kaggle/data*

### Data Loading

Data loading is accomplished by the `load_data` function in model_inference.py. We use the given scan parameters
provided in the DICOM file to rescale the given data to Hounsfield Units (HU). This is a unit where pure water is 0 and
high density material (e.g., bone) is 1.

Each implementation requires a different scaling of the data. For example, the 3D UNet requires data be raw HU in the range [0, 1]. Bi-Directional ConvLSTM U-Net requires data to be converted from raw HU to [0, 255].

## Implementations Investigated

### [Bi-Directional ConvLSTM U-Net with Densely Connected Convolutions](https://arxiv.org/pdf/1909.00166.pdf)

TBD

### [3D UNet](https://arxiv.org/pdf/1606.06650.pdf)
*The code for the 3D UNet and the pretrained weights based on the work of [GitHub user
rekalantar](https://github.com/rekalantar/CT_lung_3D_segmentation)*

From rekalantar:  
*In order to detect lung lesions in CT 3D volumes, the lung needs to be segmented from the images. This project inspired
by the Kaggle Data Science Bowl 2017, aimed to automate 3D lung segmentation from the CT scans using a 3D U-Net model.
These allow calculation of paramterers such as the lung volume and Percentile Density (PD) from the CT scans. The
dataset provides 2D and 3D images along with the masks provided by radiologists. The code was written for use in Google
Colab and the dataset can be directly downloaded from the Kaggle database with personal API tokens.*

We modified the provided code to apply the model trained by rekalantar to the data from the Kaggle Pulmonary Fibrosis
competition. We used the pretrained network provided by rekalantar, which was trained on data from the Kaggle Data Science Bowl 2017. We executed the model on one of our data volumes. Results are shown below:

![](https://github.com/shashankmanjunath/ec601-term-project/blob/smanjunath/project-3/example_outputs.gif)

## Definition of Architecture (Block Diagram)

![](https://github.com/shashankmanjunath/ec601-term-project/blob/master/F-PuPS%20Block%20Diagram.png)

## Technology Selection and Justification

TBD

## Functional Demonstration of Major User Story

TBD

