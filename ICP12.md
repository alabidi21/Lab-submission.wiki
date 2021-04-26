**# 1. Description about the ICP**
In this ICP we used data for stock price to create LSTM model and evaluated it's prediction.

**# 2. Objective **

a. Learn the basic of RNN and LSTM model.
b. Learn the step to prepare the time serial data to build LSTM model.
c. learn how to build LSTM and evaluate it's prediction ability.

**# 3. Implementation **

a. This screenshot shows the required packages we need them to finish this task

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP12/Documentation/2021-04-26%20(9).png)

b. This screenshot shows the dataset loading. I used dataset for New York stock price from Kaggle and this is the link for this data 

(https://www.kaggle.com/dgawlik/nyse). It include 851264 rows and 7 columns

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP12/Documentation/2021-04-26%20(1).png)

c. This screenshot shows the data frame  which include only close column and plot for this column overtime.

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP12/Documentation/2021-04-26%20(2).png)

d. This screenshot shows the steps for data preprocessing start with scaling of the dataset then split the data to train and test sets.

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP12/Documentation/2021-04-26%20(3).png)

e. This screenshot shows how I convert the array to data matrix

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP12/Documentation/2021-04-26%20(4).png)

f. This screenshot shows reshaping the dataset and importing some package needed to build the LSTM model. After that start training the model. 
The val. loss drop with every run which means the model training is good.

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP12/Documentation/2021-04-26%20(5).png)

g. This screenshot shows the steps to predict using the train and test dataset.
Also, it show our measurement of RMSE which was 79 and for test data was 104 which means the model perform well. 

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP12/Documentation/2021-04-26%20(6).png)

h. these screenshots shows the steps to perform the plot which shows the predictions using the train and test data compared to the real data. 

This plot shows the model was well trained and the prediction was good. We can see the green color which is test data predicted for the actual blue data trend and they are almost have the same trend. 

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP12/Documentation/2021-04-26%20(7).png)

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP12/Documentation/2021-04-26%20(8).png)

**# 4. Video link **

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=e7392c48-29bb-429c-8911-ad16017bd68c


**# 5. Conclusion **
I learned the basic concept of RNN and LSTM model and how to prepare the dataset and build the model. However, I still have some challenge with steps of data preprocessing and I got confused when I tried to add the date to analysis. 