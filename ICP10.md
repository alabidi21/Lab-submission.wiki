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

h. This screenshot shows the reducing sample of observation with positive view.




