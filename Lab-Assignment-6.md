# **Lab Assignment 6**

Arunit Gupta - 7, 
Marmik Patel - 19

### Implement a client application for your video data, where the features, key frame and metadata is extracted and sent over to Storm using Kafka. 


**Implementation:**

* Here for the input I gave is a video of Cancer.

* Kafka Producer Application can extract features, metadata, individual frames, Keyframes and metadata and will be able to send data. 

* Kafka Consumer can be used by storm to consume it.Consumer Application can consumer Keyframes and Generate Video out of it.


**Input:**

Sample1.mkv Video 

**Output:**

Commands
java -cp <jarname> <filename> TopicName VideoName
Java -cp KafkaProducer SimpleProducer Arunitest6 sample1.mkv

**Mainframes Created**


![](https://github.com/arunitgupta/Real-time-big-data-analytics/blob/master/Lab%206%20-%20kafka%20Producer-Consumer/Documentation/pic2.png)


**Metadata Extraction**

![](https://github.com/arunitgupta/Real-time-big-data-analytics/blob/master/Lab%206%20-%20kafka%20Producer-Consumer/Documentation/pic1.JPG)

**Panapto Video Creation**

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=88b3c5ce-38f6-43d8-86e5-8eebba189980
