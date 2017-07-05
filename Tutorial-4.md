NAME: Nageswara rao Nandigam

***
ClassID: 18

***
StudentID: 16244177

***
Lab Assignment #4

***
**1.In Class Question**

**Write a simple spark program to read a dataset and do the following tasks**

***
**a.Extract Triplets using OpenIE**

code:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/1-code.PNG)

Output:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/1-out.PNG)

***
**b.Extract Semantic Meaning using ConceptNet**

code:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/2-code.PNG)

Output:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/2-out.PNG)

***

**c.Extract Synonyms using WordNet**

Code:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/3-code.PNG)

Output:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/3.PNG)

***
**d.Group the Data into LDA in below given pipeline and compare results**

***

**i.Data=>LDA**

Code:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/4-1.PNG)

Output:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/4-1%20out.PNG)

***
**ii.Data=> NLP =>LDA**

Code:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/4-2.PNG)

Output:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/4-2%20out.PNG)

***

**iii.Data=>NLP=>StopWord=>LDA**

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/4-3%20out.PNG)

***

**iv.Data=>NLP=>StopWord=>TFIDF=>LDA**

Code:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/4-4%20TFIDF.PNG)

Output:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/4-4%20out.PNG)

***
**2.Take home Question**

**Create a simple question answering system as an extension of the dataset and tasks done in (1).Continuation from Tutorial 3.** 

***

Designed question and answer system using triplet extraction and storing it in array list and matching with question and extracting predicate from triplets.

Code:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/2-code2.PNG)

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/2-code3.PNG)

Output:

Question 1:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/2-1.PNG)

Answer:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/2-1Out.PNG)

Question 2:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/2-2.PNG)

Answer:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/2-2%20out.PNG)

Question 3:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/2-3.PNG)

Answer:

![](https://github.com/Nagumkc/CS5560_KDM_Lab-assignments/blob/master/Lab%204/Documentation/2-3%20out.PNG)
