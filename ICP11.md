**# 1. Description about the ICP**

In this ICP I used dataset from Keras for small images classification (CIFAR10) to replicate the CNN model that we used in the class.

**# 2. Objective**

1. Use another dataset to build CNN model
2. Training the model
3. Find the accuracy of the model
4. Find the prediction of the model

**# 3. implementation**

a. In this screenshot we import the required packages to build CNN model and loading the dataset from Keras and check for the shape of the dataset.

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP11/Documentation/2021-04-19%20(6).png)

b. This screenshot show the normalizing the image, entered values for some parameter, and model building.

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP11/Documentation/2021-04-19%20(7).png)
 
c. This screenshot show compiling the CNN model and training the model.

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP11/Documentation/2021-04-19%20(8).png)

d. This screenshots show the prediction for the model 

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP11/Documentation/2021-04-19%20(9).png)

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP11/Documentation/2021-04-19%20(10).png)

e. accuracy of the model

   59.7%

f. Describe the Dataset

This dataset consist of 60000 32*32 color images in 10 classes. Every class has 6000 images. There were 50000 training images and 10000 test images. 

g. Hyper parameters that you have used 

I used 2 layers for the model and I added dropout to improve the model accuracy. However, still the accuracy with 57% and 60%.

h. Any other observation that you have made

I notice the model improved by adding more layers. On the other hand the model become worse when I added patch size= 120, 156, 256.

**# 4. Video link **

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=1330cf94-8a83-4b36-b6de-ad0f017f6bd1

**# 5. Conclusion **

I learned how to build new CNN model and the basic knowledge to finish that. However, I still struggle to choose the best dataset and preprocessing steps that improve the model accuracy.
