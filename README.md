Semiconductor wafer has lot of defect in the wafer and they are of various type and multiple defect are present on single wafer. By knowing what kind of defect the wafer are getting we 
can map it back to the level in which it has the defect using this information we can improve the production of wafers.

It is an implementation of research paper named **"Efficient Mixed-Type Wafer Defect Pattern Recognition Based on Light-Weight Neural Network"**

Dataset used : https://www.kaggle.com/datasets/co1d7era/mixedtype-wafer-defect-datasets

Summary of paper :
In the proposed model, the CBAM (convolutional block attention module) is introduced to enhance feature extraction capabilities, a separate downsampling layer is
designed to accelerate inference speed, and large kernel convolution is applied to reduce the loss of detailed features in downsampling operations.

The model consist of 4 major modules

1.Stem Block : Stem Block is responsible for extracting basic features from input images and preparing the data for further processing.
2. Improved MBConv Module : Main feature extraction module of the model is an inverted residual structure with CBAM. This structure can enhance the performance of the
    model while effectively reducing the computational cost and the number of parameters.
3. Separate Down sampling Layer : It can effectively retain useful feature information while compressing the spatial resolution of feature maps. AvgPool aggregates the learned features
    and inputs them into the classifier.
4. Classifier : The classifier consists of a fully connected layer and a Sigmoid function. The fully connected layer outputs eight values, each representing one of the eight types of wafer
     defects. These values are converted into probability values through the Sigmoid function. If the probability value output by the classifier is greater than or equal to 0.5, it is determined
     that the corresponding type of wafer defect exists.

Working

1. Preprocess the wafer map and convert it into the 3 x 224 x 224  image.
2. Extract the basis function using STEM block.
3. Use Improved MBConv Block for efficient feature extraction.
4. Use SDL with 9x9 convolution for down sampling and repeat these step 4 times
5. Apply global AVG pooling to compress the feature.
6. Use fully connected layer to generate the 8 output.
7. Use sigmoid function to get the probability corresponding to all classes and whose ever class probability is higher than 0.5 the defect belong to that class of defect. 

Others
Input image is of size 56 x 56 which is converted into 3 x 224 x 224 after preprocessing.
The WM38 dataset has imbalanced distribution of class so we add some data after rotating it.
Achieved accuracy of 98.69% on WM38 data set. It can process more than 1300 wafer per second.

