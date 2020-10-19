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

### [Bi-Directional ConvLSTM U-Net with Densely Connected Convolutions](https://arxiv.org/pdf/1909.00166.pdf)

*The code for the Bi-Directional ConvLSTM U-Net is based on the work of [GitHub user
rezazad68](https://github.com/rezazad68/BCDU-Net)*

In the paper referenced [here](https://arxiv.org/pdf/1909.00166.pdf), the authors explain that:
> Among the existing networks, U-Net has been successfully applied on medical image segmentation. In this paper, we propose an extension of U-Net, Bi-directional ConvLSTM U-Net with Densely connected convolutions (BCDU-Net), for medical image segmentation, in which we take full advantages of U-Net, bi-directional ConvLSTM (BConvLSTM) and the mechanism of dense convolutions.

The model is shown by the authors to achieve state of the art performance on retinal blood vessel segmentation, skin lesion segmentation, and lung nodule segmentation. An image of the network is shown below:

![BCDU-Net block diagram](https://raw.githubusercontent.com/rezazad68/BCDU-Net/master/output_images/bcdunet.png)

We began by replicating the results of the authors, using the SCC to train the model on the annotated dataset used by the authors. Once complete, we integrated our Kaggle IPF dataset with the model to achieve segmentation results. We do not have annotated IPF data so there are no score metrics available, however visually the results appear quite impressive. The results for one of our data volumes is shown below:

![BCDU-Net IPF Results GIF](https://github.com/JakeHellman/BCDU-Net/blob/master/Lung%20Segmentation/my_sample_results.gif)

## [DeepLab](https://arxiv.org/pdf/1606.00915.pdf)
*The code for the DeepLab Demo is sourced from the [Tensorflow Model Zoo on Github](https://github.com/tensorflow/models/tree/master/research/deeplab)*

The model below shows the DeepLab architecture which at a high level is comprised by an encoder/decoder with the goal of segmenting images.

![DeepLab Architecture](https://github.com/SimonSaiGilbert/601ProductDesign/blob/master/Project%203/DeepLabArchitecture.png)

The network outputs a segmentation map that might look like the image below. While the network performs well on images which contain "commonplace" objects, it is not trained for medical segmentation. Our data do not have pre-labeled segmentation masks, so we are unable to re-train the DeepLab architecture to suit the needs of this project.

![DeepLab Segmentation Demo](https://github.com/SimonSaiGilbert/601ProductDesign/blob/master/Project%203/SegmentationExample.png)

## TF Object Detection API based on [FasterRCNN](https://arxiv.org/pdf/1506.01497.pdf)+[InceptionResNet](https://arxiv.org/pdf/1602.07261.pdf) V2
*The code for the TF Object Detection API is sourced from the [Tensorflow Model Zoo on Github](https://github.com/tensorflow/models/tree/master/research/deeplab)*

This implementation is very successful at identifying common objects in images, but is ultimately not very useful for this project. The network segments images by drawing bounding boxes as shown below. While this can be used for a myriad of tasks, segmenting lungs which are oblong in shape is not one of them.

![](https://github.com/SimonSaiGilbert/601ProductDesign/blob/master/Project%203/BoxSegmentation.jpeg)

## Definition of Architecture (Block Diagram)

![](https://github.com/shashankmanjunath/ec601-term-project/blob/master/F-PuPS%20Block%20Diagram.png)

The general flow of our architecture is as follows:

1. A clinician uploads their patients' scan to the user interface
2. Scan is sent to system storage
3. Scan is sent as input to trained neural network which generates prognosis
4. Prognosis sent to storage
5. Prognosis sent to user interface

## Technology Selection and Justification

We have decided to move forward with the BCDU-Net demonstrated above. This decision was based upon the fact that the BCDU-Net implementation provided better results on our data than the 3D UNet. Therefore, we have selected the technology we will use for the *Trained Neural Net* portion of the block diagram above. In the upcoming sprints we will tackle technology selection for the *Storage* and *User Interface* blocks.

## Functional Demonstration of Major User Story

For the functional demonstration, see GIF results in the section **Implementations Investigated**.

