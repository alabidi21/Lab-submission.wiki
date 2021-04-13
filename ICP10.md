# **1.Description about the ICP**

In this ICP I learned how to prepare data to conduct sentiment analysis using Python in Google Colab. Also I conduct the steps of preprocessing the data to be ready for sentiment analysis using the deep learning model. I made some changes in the hyperparameter of the model and compared the test accuracy with results that we got in the class. 

**# 2.Objectives** 
 
The main goal of this ICP is was to know how to conduct sentiment analysis starting from the initial steps of data preparation and adjusting the model hyperparameter of the deep learning model to get the best test accuracy result and prevent the overfitting of the model.
 
# **3.Implementation (include screenshots with explanations)**

a. This screenshot show the result of the test accuracy after I split the dataset using 80/20 ratio. The test accuracy increased to 93.8% compared 92.4% for 70/30 ratio which used in the class. 

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP10/Documentation/2021-04-09%20(2).png)

b. This screenshot shows increasing one more layer in the model.

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP10/Documentation/2021-04-09%20(3).png)

c. This screenshot shows the test accuracy decreased after increasing one layer in the model.

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP10/Documentation/2021-04-09%20(6).png)

d. This screenshot shows dropping one layer of the model.

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP10/Documentation/2021-04-09%20(7).png)

e. This screenshot shows the minimal change in the test accuracy after dropping one layer from the model.

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP10/Documentation/2021-04-09%20(8).png)

f. This screenshot shows increasing the dropout ratio to 0.6 

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP10/Documentation/2021-04-09%20(9).png)

g. This screenshot shows the minimal change in the test accuracy after increasing the dropout ratio to 0.6

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP10/Documentation/2021-04-09%20(10).png)

h. These screenshots shows the reducing sample of observation with positive, neutral, and negative views.

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP10/Documentation/2021-04-09%20(11).png)

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP10/Documentation/2021-04-09%20(12).png)

i. This screenshot shows changing the batch size and the decreasing the test accuracy after decreasing the batch size.

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP10/Documentation/2021-04-09%20(13).png)

**# 4.Summary of the comparison between the result for model in the class and after the changes in the assignment.**

|      Parameter| Original     |   Assignment change   |  Results     | Explanation      |
|---------------|--------------|-----------------------|--------------|------------------|
|Train/test ratio |  70/30     |    80/20              |  Original Test accuracy: 92.4% \Assignment test accuracy:93.8%|     We can see the accuracy of the model had increased when we increased the training data set to 80%. This is due to the decrease in data discrepancies and improving the accuracy of the resulting estimates.             |
|   Number of layers              |  3 layers           |Increase one layer. Total layers=4\Decrease one layer. Total layers=2| Assignment test accuracy 91.3%\ 92%                              |  As you can see when I increased the number of the layer by one layer, the test accuracy decreased. Also, when I decreased the number of layer by one layer, the test accuracy decreased as well. This means the 3 layer is worked perfect for this dataset. This is no specific rule that help to identify the number of layer in neural network model and we need to test the hypermeter until we got the best accuracy.                |                  
| Dropout ratio           |   0.5         |      0.6                 |       Assignment test accuracy 92%                        | When I increased the dropout ratio the test accuracy of the model minimally decreased. This is may be due to more network become less sensitive to  specific weight of neuron .                   |
|                Sampling          |      8000        |     5000                      |   Assignment test accuracy 88.3%                                                |        When we reduce the sample of our observations, the test accuracy reduced significantly. This because splitting of the dataset and the hyperparameter values of the model need to be adjusted according to this sample number.         |
|     Batch size                 |   256            |  156                          |       91.7%                    |  When I reduced the batch size the test accuracy decreased. It supposed to the test accuracy to be increased with reduction of batch size because the gradient descent will be easily parallelized which effecting the speed of model training.                       |

**# 5. Video link **

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=8f21af94-4869-4e00-a2ee-ad09000b0358

**# 6. Conclusion**
I learned how to prepare dataset to conduct sentiment analysis and build deep learning model. Also, I learned how to adjust the parameter of the model to get the best test accuracy. I get confused with some mathematical concept in the hyperparameter of the deep learning model. 
