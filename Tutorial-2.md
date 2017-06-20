                                             Tutorial 2
                                     Knowledge Discovery Management

***
Name : Nageswara Rao Nandigam

Class ID : 18

***
Lab assignment #2

***
**1.In Class Question**

**Generate the output (changes or transformations in the data) manually when the following Spark tasks are applied on the input text. Show your output in details.**

**Input: The dog saw John in the park The little bear saw the fine fat trout in the rocky brook.**
***
**a.Map vs FlatMap**

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/1_a.jpg)

***
**b.Map Reduce**

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/1_b.jpg)
***

**C.Group by Starting Letter (Draw diagram how the spark methods used changes the data similar wordcount diagram as shown below)**

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/1_c.jpg)

***
**2.In Class Question**

**Write a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).**

***
**a.Write a function Fin Java using CoreNLP to extract Lemmatized Words **

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/lemm_2.PNG)

***
**b.Call the function F from a SparkTransformationfunction**

Highlighted in diagram where I called NLP function and applied group by transformation

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/spark-funct.PNG)

Output:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/2_out.PNG)

***
**3.Take home Question**

**Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.**
***

1) **NLP function and storing results in hashmap**

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/doing%20NLP_hashmap.PNG)

***

2) **Detecting answer type and calling nlp function in spark transformation function**

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/call_NLP.PNG)

***

3) **Applying spark transformations and actions to get final answer for each question**

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/trans_actions.PNG)

***
**Output:**

Question 1: where type

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/q1.PNG)

Answer:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/q1_out.PNG)
***
Question 2: When type

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/q2.PNG)

Answer:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/q2_out.PNG)

***
Question 3:Who type

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/q3.PNG)

Answer:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%202/Documentation/q3_out.PNG)




