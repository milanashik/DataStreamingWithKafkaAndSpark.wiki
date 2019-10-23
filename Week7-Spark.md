Date: Oct 21 - Oct 25, 2019

# Spark Introduction

# Spark Installation

For installation in host machine:

Follow the following link:

https://spark.apache.org/docs/1.2.2/spark-standalone.html

https://ronnieroller.com/spark/kafka-message-processor

While running the ```sbin/start-slaves.sh``` command, we got the error:
```
localhost: ssh: connect to host localhost port 22: Connection refused
```
### Troubleshooting above error:
We found this link: https://stackoverflow.com/questions/17335728/connect-to-host-localhost-port-22-connection-refused and we tried:
```
Remove SSH with the following command:
sudo apt-get remove openssh-client openssh-server

Install SSH again with:
sudo apt-get install openssh-client openssh-server

```
After this, we tried again and it worked.

# Maven Project
We created a new java [kafkaspark project](https://github.com/milanashik/DataStreamingWithKafkaAndSpark/tree/master/SparkKafka/kafkaspark) using Eclipse.

### Some Reading
https://spark.apache.org/docs/2.2.0/streaming-kafka-0-8-integration.html

https://spark.apache.org/docs/latest/streaming-programming-guide.html#linking

https://spark.apache.org/docs/2.2.0/structured-streaming-kafka-integration.html

https://spark.apache.org/docs/latest/streaming-kafka-0-10-integration.html  (latest)



 