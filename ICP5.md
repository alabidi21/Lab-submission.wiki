**# 1. Description about the ICP**

In this ICP we learned to do text data preprocessing and calculating the TF and IDF and Cosine similarity using Pyspark. I started with tokenization and lemmatization and then ngram and find the top 10 words in each task. The data used in these operations later used to find the TF and IDF and then used the word2Vec to calculate the cosine similarity.

**# 2. Objective**   

a. Learn the steps of preprocessing of unstructured data.

b. learn to perform all these steps using Pyspark

c. Learn the calculation of the cosine similarity using Word2vec

**# 3. Design/ implementation (include screenshots with explanations)**

a. This screenshot shows the installation of pyspark and importing the needed libraries and starting the first task
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23.png)

b. This screenshot shows the starting spark session and assign the 5 text document in dataframe and start the preprocessing operations
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(21).png)

c. This screenshot shows count of  the TF-IDF 10 words 
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(2).png)

d. This screenshot shows starting with second task and installing spark NLP package and the need setting on Google Colab
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(3).png)
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(4).png)

e. This screenshot shows starting Spark NLP annotator on Pyspark Ml
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(5).png)

f. These screenshots shows pipeline of tokenizer, document, normalizer to prepare for lemmatization and results checks
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(6).png)
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(7).png)

g. These screenshots shows the top 10 lemmatized words and then change string to array and calculating TF and IDF
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(8).png) 
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(9).png)
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(10).png)

i. These screen shots shows the starting the task 3 to find the top 10 TF-IDF from ngrams documents
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(11).png)
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(12).png)
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(13).png)


h. These screenshots shows the using Word2Vec to calculate the cosine similarity 
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(14).png)
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(15).png)
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(16).png)
![](https://github.com/alabidi21/Lab-submission/blob/main/ICP5/Documentation/2021-02-23%20(17).png)

**# 4.Video link **

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=42695578-071c-41f4-a1b6-acd9004b1db0

**# 5. Conclusion **
There were no difference in words cosine similarity between document without NLP and the lemmatized one. This is probably because they have the same text. 
This ICP leaned me different skills in programming and the basic initial steps of data mining using Pyspark. Additionally, the calculation of TF and IDF and its importance in text data mining.