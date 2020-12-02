# Model Training
## Data Loading

In our previous sprint, we identified an issue with scan sizes. In particular, our scan sizes of `(depth, 512, 512)` were too large for the GPUs we could access, and led to out-of-memory errors. Furthermore, the `depth` dimension was frequently extremely inconsistent in size, with some images having depths of several hundred scans, while others had depths of a dozen scans or less. In order to mitigate this data size and inconsistency issue, we implemented padding and rescaling operations to create consistent `(128, 64, 64)` scans. Our data resizing functionality implements the following logic

1. Resample height and width dimensions to `(64, 64)`
2. If depth dimension is less than 128, we zero-pad it to 128
3. If depth dimension is larger than 128, we resample it to 128

This provides us with a consistent array size on which to apply our downstream FVC prediction techniques.

## Loss Function

Prediction of FVC, rather than being the more standard classification type problem typically solved using neural network based techniques, is a regression problem. Instead of deciding what class an image represents, we want our model to predict an analog FVC value. This requires using a regression-based loss function. Typically, in this situation, Mean Square Error (MSE) is used as a loss function. However, we decided to focus on Root Mean Square Error (RMSE) for more standard scaling. This allows us to easily compare our network loss over different loss functions, such as L1 loss. We experimented with different loss functions and found RMSE to lead to the best results.

# Results

Our first experiment consisted of loading in existing weights into our BCDU-Net backbone model, and adding convolutional layers combined with fully connected layers in order to integrate our categorical data with the segmentation maps generated from the segmentation maps. For a first experiment, we did not freeze the weights of our segmentation network, but rather allowed them to be changed by backpropagation. On our 5-user test dataset, we had the following results:

| True FVC | Predicted FVC |
|   ---    |      ---      |
|   3020.0 |     2306.59   |
|   2739.0 |     3048.71   |
|   3294.0 |     3572.02   |
|   2925.0 |     3558.66   |
|   1930.0 |     2593.07   |

This corresponds to an RMSE of 519.37, and a Laplace log likelihood of -12.684. For reference, the winning submission on Kaggle had a score of -6.83 (a less negative Laplace log likelihood value is better. This is a large RMSE value. Our next experiments will include freezing our segmentation model backbone, as well as modifying our "regression head" to improve model performance.

For our next experiment, we froze network backbone weights, and only trained the regression head. In addition to training much more quickly (training the full model takes ~11.11 hours, while training just the regression head takes ~3.5 hours), this proved to be slightly more accurate, yielding the following results:

| True FVC | Predicted FVC |
|   ---    |      ---      |
|   3020.0 |     2767.97   |
|   2739.0 |     2688.72   |
|   3294.0 |     2681.56   |
|   2925.0 |     2487.90   |
|   1930.0 |     2768.04   |

This corresponds to an RMSE of 437.98, and corresponds to a Laplace Log Likelihood value of -10.707.

# User Interface
We also focused this sprint on how our final product will function. We initially came up with a basic outline for operation. The outline is as follows:

- Prompt user to select the patient they'd like to investigate (file picker)
- Provide user with three options once they've selected a patient
    - View the available CT scan data (before processing)
    - View the segmented lung images (after segmentation)
    - Predict the FVC value for the patient (after running model)

As discussed in Sprint 4, we used Tkinter for this implementation. Some screenshots are shown below:

### Opening window
![opening window](https://github.com/shashankmanjunath/ec601-term-project/blob/gui-dev/screenshots/opening_screen.png)

### Select patient
![file picker](https://github.com/shashankmanjunath/ec601-term-project/blob/gui-dev/screenshots/file_picker.png)

### Select an action
![select action](https://github.com/shashankmanjunath/ec601-term-project/blob/gui-dev/screenshots/select_action.png)

### View CT Scan
![view ct scan](https://github.com/shashankmanjunath/ec601-term-project/blob/SimonSaiGilbert-patch-2/view_ct_scan.png)

In progress:
- Allow multiple scan slices to loaded into window
- Add scroll bar
- Run segmentation code from tkinter window

# For the Final Sprint

In the final sprint, we will -
- Improve results from the model
- Finish tying together all of the features into the application
    - Viewing, segmenting, FVC prediction
- Prepare poster and video