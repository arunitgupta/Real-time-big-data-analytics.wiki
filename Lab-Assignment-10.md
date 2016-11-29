**# LAB ASSIGNMENT 10**

Arunit Gupta
Marmik Patel

Development of a Distributed/Real-Time Image (or Audio or Video) Classification Application related to your project following the similar workflow shown in Tutorial 10.

1.	Client: Image Feature Extraction & Recognition Application - Client/Kafka/MongoDB

2.	Spark: Image Classification (Training: Model Building & Evaluation) - Kafka/Spark/MongoDB

3.	Storm: Real-time Image Recognition (Testing: Recognition) - Kafka/Storm/MongoDB


Focus is to build a model (built by Spark and stored in MongoDB) to generate the classifier bolts in Storm. With this topology, we were able to generate 4 classes to determine if an image was a brain cancer (Class 1), a lung cancer (Class 2), breast cancer (Class 3), or a Prostate Cancer (Class 4).

Input: Images of MRI from Brain, lung, breast and prostate cancer.

Output
