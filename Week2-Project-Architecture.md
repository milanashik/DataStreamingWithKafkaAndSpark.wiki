Date: Sept 9 - Sept 13,2019
# Project Backlog
## S1.2 Architectural Study

### S1.2.1 Motivation
The main motivation of this project is to implement system that is capable of streaming data, transform it, and analyze it in a real time. We are going to use data pipeline consisting different middleware components and following different pattern like messaging and publish subscribe.
![Data pipeline](https://github.com/milanashik/DataStreamingWithKafkaAndSpark/blob/master/screenshots/3.png)

### Data Source
Data Sources are the producer of data for streaming process. Data source can be anything. We have discussed about our data source in more details in [Week1](https://github.com/milanashik/DataStreamingWithKafkaAndSpark/wiki/Week1).

### Message Queue
Queues are in FIFO - First in First Out order. In messaging, we can send message i.e. put message in queue. We can receive message i.e. get message from the queue. Message queue is temporary message storage. I message queue architecture, there are producers and consumers. Producers are the one who create the messages and consumers are the one who receive the messages. Message queue provides asynchronous communications decoupling producer from consumer.

### Data Transformation
Transformation transform our data from one form to another. Some of transformation operations are like map, filter, count etc. Its very important tool for analytics purpose.

### Database:
We store our data persistently in database.

### Real time App:
We can monitor real time data using UI of real time application.

## S1.2.2 Technology Stack
![Data pipeline](https://github.com/milanashik/DataStreamingWithKafkaAndSpark/blob/master/screenshots/4.png)
These are the main technologies used in our project:
1. Kafka

According to confluent, one of the platform provider for Apache Kafka:
> Apache Kafka is a community distributed streaming platform capable of handling trillions of events a day. Initially conceived as a messaging queue, Kafka is based on an abstraction of a distributed commit log. 

https://www.confluent.io/what-is-apache-kafka/

2. Spark
> Apache Spark™ is a unified analytics engine for large-scale data processing.

https://spark.apache.org/

3. memSQL
> MemSQL is a distributed, relational database that handles both transactions and real-time analytics at scale. Querying is done through standard SQL drivers and syntax, leveraging a broad ecosystem of drivers and applications. 

https://docs.memsql.com/

4. Tableau
> Tableau is a powerful and fastest growing data visualization tool used in the Business Intelligence Industry. It helps in simplifying raw data into the very easily understandable format.

https://www.guru99.com/what-is-tableau.html
## S1.2.3 System Components
The following diagram shows the main components of the project and how they communicate with each other.
![Data pipeline](https://github.com/milanashik/DataStreamingWithKafkaAndSpark/blob/master/screenshots/5.png)

We can connect the data source to Kafka topic using Kafka Connect. There are different connectors available in the market. Among different connector providers, Confluent is one of the popular one. One can go to their site and check for the connectors they need. 

https://docs.confluent.io/current/connect/index.html

https://www.confluent.io/connectors/

Once we publish data to Kafka topic, we can use Apache's Spark form data transformation and analysis purpose. The data obtained from that will be saved to memSQL database. To connect memSQL database with spark, we have Spark Connector.

https://docs.memsql.com/memsql-and-spark/v6.8/spark-connector/

We can ingest data from database to Tableau by simply using their connector and visualize the data.

https://help.tableau.com/current/pro/desktop/en-us/examples_memsql.htm