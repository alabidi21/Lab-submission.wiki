**# 1. Description about the ICP**
 by using the code that used in the class the LDA model should be run for at least 10 times using gensim package and adjust the value of 3 hyperparameter every time. In every run I recorded the coherence score and visualize the model using pyLDAvis. After that I compared the coherence score in every run with baseline score and found the values that show the good model fit depending on visualization using pyLDAvis.

**# 2. Objective** 
a. The structure of LDA model and role of every paramater in the model.
b. Using gensim package to creat the LDA model.
C. Checking the model good fintness.

3. Write down the coherence scores, the 3 hyperparameters and their values, and compare them with each other and with the base line source code values (coherence score = 0.423).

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



