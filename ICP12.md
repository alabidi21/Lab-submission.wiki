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