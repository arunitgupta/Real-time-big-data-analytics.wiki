**# # LAB ASSIGNMENT 10**

_### Arunit Gupta, Marmik Patel_

Development of a Distributed/Real-Time Image (or Audio or Video) Classification Application related to your project following the similar workflow shown in Tutorial 10.

1.	Client: Image Feature Extraction & Recognition Application - Client/Kafka/MongoDB

2.	Spark: Image Classification (Training: Model Building & Evaluation) - Kafka/Spark/MongoDB

3.	Storm: Real-time Image Recognition (Testing: Recognition) - Kafka/Storm/MongoDB


Focus is to build a model (built by Spark and stored in MongoDB) to generate the classifier bolts in Storm. With this topology, we were able to generate 4 classes to determine if an image was a brain cancer (Class 1), a lung cancer (Class 2), breast cancer (Class 3), or a Prostate Cancer (Class 4).

Input: Images of MRI from Brain, lung, breast and prostate cancer, Video of Cancer transition and stages are provided in .mkv format.

Output: Storm Topology and MongoDb data stored in MLAB.

****## Input
### Class 1-Brain Cancer
![](https://github.com/arunitgupta/Real-time-big-data-analytics/blob/master/Lab%2010%20-%20Full%20Workflow%20Cancer%20Data%20Cells/Documentation/Class%201/brain1.png)

### Class 2- Breast Cancer
![](https://github.com/arunitgupta/Real-time-big-data-analytics/blob/master/Lab%2010%20-%20Full%20Workflow%20Cancer%20Data%20Cells/Documentation/Class%202/breast1.png)

### Class 3- Lung Cancer
![](https://github.com/arunitgupta/Real-time-big-data-analytics/blob/master/Lab%2010%20-%20Full%20Workflow%20Cancer%20Data%20Cells/Documentation/Class%203/Lung1.png)

### Class 4- Prostate Cancer
![](https://github.com/arunitgupta/Real-time-big-data-analytics/blob/master/Lab%2010%20-%20Full%20Workflow%20Cancer%20Data%20Cells/Documentation/Class%204/Prostate1.png)


## ****OUTPUT

## ****TOPOLOGY
![](https://github.com/arunitgupta/Real-time-big-data-analytics/blob/master/Lab%2010%20-%20Full%20Workflow%20Cancer%20Data%20Cells/Documentation/ImageClassTopology.png)

## ****MongoDB Output
![](https://github.com/arunitgupta/Real-time-big-data-analytics/blob/master/Lab%2010%20-%20Full%20Workflow%20Cancer%20Data%20Cells/Documentation/MLabImageClassData.png)

*****************************************END******************************************************

