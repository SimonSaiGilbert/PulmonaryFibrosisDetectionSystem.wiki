# Sprint 4
## Writing NN Boilerplate Code

During this sprint, we implemented a system with which we can input our data, both image and categorical, to an arbitrary neural network model. The system handles data input, graph compilation, metric tracking, and model weight saving. 

To set this system up, we faced several setbacks, detailed below.

Fully Convolutional Neural Networks (FCNNs), as used in this project, place no constraint on image size. We counted on this attribute of FCNNs, as we cannot place guarantees on the size of the incoming scan data. We illustrate an FCNN below:
    ![FCNN](https://miro.medium.com/max/3486/0*jIBAjzSynvcV-lvO.png)
Incoming CT Scans can have a varying number of slices, and we want to make use of this information in a meaningful manner. However, TensorFlow does not easily enable passing varying input sizes into models. As an illustrative example, two of the scan inputs to our model have size `(1018, 512, 512)` and `(346, 512, 512)`. TensorFlow requires a tightly packed array input (e.g., numpy array). We cannot concatenate the models on axis 0, as this would mix each patient's data. However, if we expand the dimensionality of the array to `(1, num_slices, 512, 512)`, we can't concatenate on axis 0, as axis 1 does not match. Therefore, we decided to zero-pad our data to the maximum number of slices for each array, so all arrays have size `(1018, 512, 512)`. This is an inefficient solution, as it requires a large amount of memory to store large 3D arrays.

