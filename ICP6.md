**# 1. Description about the ICP**
 by using the code that used in the class the LDA model should be run for at least 10 times using gensim package and adjust the value of 3 hyperparameter every time. In every run I recorded the coherence score and visualize the model using pyLDAvis. After that I compared the coherence score in every run with baseline score and found the values that show the good model fit depending on visualization using pyLDAvis.

**# 2. Objective** 
a. The structure of LDA model and role of every paramater in the model.
b. Using gensim package to creat the LDA model.
C. Checking the model good fintness.

**# 3. Write down the coherence scores, the 3 hyperparameters and their values, and compare them with each other and with the base line source code values (coherence score = 0.423).**

With minimally change the values of these 3 parameters (chunksize, alpha, eta) we can see how the coherence score changed from the base line score(0.423) in addition to change in pyLDAvis’s output and the bubbles became overlapping which gives us idea the fitness of the model.

Run	 Chunksize 	 Alpha 	  eta	  Coherence Score

1	100	        0.01  	0.4	0.46974

2	200	        0.02	0.41	0.43049

3	300	        0.03	0.42	0.41938

4	400	        0.04	0.43	0.42816

5	500	        0.05	0.44	0.45270

6	600	        0.06	0.46	0.42234

7	700	        0.07	0.47	0.37979

8	800	        0.08	0.48	0.39306

9	900	        0.09	0.49	0.43604

10	1000	         0.1	0.5	0.42269

11	1100	        0.11	0.51	0.41085

12	1200	        0.12	0.52	0.44935

13	1300	        0.13	0.53	0.38828

14	1400	        0.14	0.54	0.42627

15	1500	        0.15	0.55	0.47772

**#4.Justify your selection of 3 hyperparameters and their respective values in each of these runs.**

I selected the 3 hyperparameters that effecting the model most:

a. Chunksize which is the number of documents to be used in each training chunk. Increasing chunksize found to speed up training and influence the quality of the model.

b. alpha which is the parameter that controls the prior distribution over topic weights in each document. I suspect with low alpha the weight in the topic distribution will goes to a single topic and with high alpha the weight will evenly distributed across the topics.

C. eta which is the parameter that control the prior distribution over word weights in each topic. I suspect to see topics will composed of fewer words.

**# 5. In your opinion, for each of these 3 hyperparameters what is the best value and why ? **

In my opinion LDA model with first run that have the lowest chunksize, alpha, and eta values is the best model because the coherence score was 0.46974 which looks better than the baseline score and there was minimal overlapping among topic in pyLDAvis’s output

**# 6. implementation**

In every run I changed the value of 3 parameters in the model then checked for the coherence score and create the pyLDAvis and then comparing all the results with the baseline coherence score value

a. This is screenshot shows the codes for model and the values of the 3 parameters and pyLDAvis of the first run

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP6/Documentation/2021-02-28%20(1).png)

b. This is screenshot shows the codes to find the coherence score for the first run. This model adjustment improve the coherence score compared with the baseline score.

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP6/Documentation/2021-02-28%20(2).png)

c. This is the screenshot that shows pyLDAvis visualization of the model in the first run. It shows the most of the bubles are not overlaped except among topic 3 and 5 and this means the model fitness is good. 

![](https://github.com/alabidi21/Lab-submission/blob/main/ICP6/Documentation/2021-02-28%20(3).png)

**# 7. Video link **

**# 8. Conclusion **
In this ICP, I run the model different times and changed values of 3 parameters to see how the model perform. It seems with small value of chunksize, alpha and eta the model perform better than the model which was build in during the class. 