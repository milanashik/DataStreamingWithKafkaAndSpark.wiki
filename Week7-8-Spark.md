Date: Oct 21 - Oct 25, 2019

# Spark Introduction
Spark is distributed, data processing engine for batch and streaming modes. Spark supports Java, Python, R, and Scala. It has different libraries like SQL, machine learning, graph computation, and stream processing. Spark powers application to rapidly query, analyze the data and transform data at scale.

### Use cases of spark: [2]
* Data integration and ETL
* Interactive analytics or business intelligence
* High performance batch computation
* Machine learning and advanced analytics
* Real-time stream processing


[1]https://jaceklaskowski.gitbooks.io/mastering-apache-spark/spark-overview.html#targetText=Spark%20aims%20at%20speed%2C%20ease,and%20interactive%20ad%20hoc%20queries.

[2] https://mapr.com/blog/5-minute-guide-understanding-significance-apache-spark/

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

We had to add dependencies in the pom.xml file. At first, we had some issues due to conflict in the version of spark, scala, and java. We used JDK 8 and the following pom.xml file to make it work.
```
<project xmlns="http://maven.apache.org/POM/4.0.0"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>

	<groupId>com.grandChallenge.project</groupId>
	<artifactId>kafkaspark</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<packaging>jar</packaging>

	<name>kafkaspark</name>
	<url>https://github.com/milanashik/DataStreamingWithKafkaAndSpark</url>

	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
	</properties>

	<build>
		<plugins>
			<plugin>
				<artifactId>maven-clean-plugin</artifactId>
				<version>3.0.0</version>
			</plugin>
			<plugin>
				<artifactId>maven-resources-plugin</artifactId>
				<version>3.0.2</version>
			</plugin>
			<plugin>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>3.7.0</version>
				<configuration>
					<source>1.8</source>
					<target>1.8</target>
				</configuration>
			</plugin>
			<plugin>
				<artifactId>maven-jar-plugin</artifactId>
				<version>3.0.2</version>
				<configuration>
					<archive>
						<manifest>
							<addClasspath>true</addClasspath>
							<classpathPrefix>lib/</classpathPrefix>
							<mainClass>com.grandChallenge.project.kafkaspark.StreaminJob</mainClass>
							<addResourcesToClasspath>true</addResourcesToClasspath>
						</manifest>
					</archive>
				</configuration>
			</plugin>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-dependency-plugin</artifactId>
				<executions>
					<execution>
						<id>copy</id>
						<phase>install</phase>
						<goals>
							<goal>copy-dependencies</goal>
						</goals>
						<configuration>
							<outputDirectory>${project.build.directory}/lib</outputDirectory>
						</configuration>
					</execution>
				</executions>
			</plugin>
			<plugin>
				<artifactId>maven-install-plugin</artifactId>
				<version>2.5.2</version>
			</plugin>
			<plugin>
				<artifactId>maven-deploy-plugin</artifactId>
				<version>2.8.2</version>
			</plugin>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-shade-plugin</artifactId>
				<version>3.1.1</version>
			</plugin>
		</plugins>
	</build>

	<dependencies>
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.12</version>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>org.apache.spark</groupId>
			<artifactId>spark-core_2.12</artifactId>
			<version>2.4.4</version>
		</dependency>

		<dependency>
			<groupId>org.apache.spark</groupId>
			<artifactId>spark-streaming_2.12</artifactId>
			<version>2.4.4</version>
		</dependency>

		<dependency>
			<groupId>org.apache.spark</groupId>
			<artifactId>spark-streaming-kafka-0-10_2.12</artifactId>
			<version>2.4.4</version>
		</dependency>

		<dependency>
			<groupId>org.apache.spark</groupId>
			<artifactId>spark-sql_2.12</artifactId>
			<version>2.4.4</version>
		</dependency>

		<dependency>
			<groupId>org.apache.spark</groupId>
			<artifactId>spark-sql-kafka-0-10_2.12</artifactId>
			<version>2.4.4</version>
		</dependency>

	</dependencies>

</project>

```
The source code: (This code is obtained from zoltan-nz's project: https://github.com/zoltan-nz/kafka-spark-project/blob/master/SparkStreamer/src/main/java/nz/zoltan/SparkStreamer.java for testing purpose). 

> We had some trouble deciding the Kafka servers either using localhost with port 9092 or 29092. We tried different combinations and the one that worked for us was the container's IP address with port 9092 i.e. 172.17.0.5:9092. Also, we had to make sure that all these containers are on same network.
```
/**
 * 
 */
package com.grandChallenge.project.kafkaspark;
import java.util.regex.Pattern;

import org.apache.spark.api.java.JavaSparkContext;
import org.apache.spark.sql.Dataset;
import org.apache.spark.sql.Row;
import org.apache.spark.sql.SparkSession;
import org.apache.spark.sql.streaming.StreamingQuery;
import org.apache.spark.sql.streaming.StreamingQueryException;

/**
 * @author student
 *
 */
public class StreamingJob {
	public static JavaSparkContext sparkContext;
	private static final Pattern SPACE = Pattern.compile(" ");
	/**
	 * 
	 */
	public StreamingJob() {
		// TODO Auto-generated constructor stub
	}
	
	/**
	 * 
	 */


	/**
	 * @param args
	 * @throws InterruptedException 
	 */
	public static void main(String[] args) throws StreamingQueryException, InterruptedException {
		StreamingJob streamJob = new StreamingJob();
		streamJob.start();
	}

	private void start() throws StreamingQueryException, InterruptedException {
		SparkSession spark = SparkSession
			      .builder()
			      .appName("SparkStreamer")
			      .config("spark.master", "local")
			      .getOrCreate();
		
		Dataset<Row> df = spark
				  .readStream()
				  .format("kafka")
				  .option("kafka.bootstrap.servers", "172.17.0.5:9092")
				  .option("subscribe", "twitter")
				  .load();
			//	df.selectExpr("CAST(key AS STRING)", "CAST(value AS STRING)");

			    StreamingQuery query = df.writeStream()
			      .outputMode("append")
			      .format("console")
			      .start();

			    query.awaitTermination();
	}

}

```
Date: Oct 28 - Nov 1, 2019
### PySpark and Docker Container
We created another project but this time with python. We felt this method more easy to use and test.

For the docker setup, we followed the following instructions:
https://levelup.gitconnected.com/using-docker-and-pyspark-134cd4cab867

When our container was ready and running, we opened the Jupyter Notebook (embedded in docker) and started coding. For code sample, we referred from this link:
https://gist.github.com/rmoff/fb033086b285655ffe7f9ff0582dedbf
```
import os
os.environ['PYSPARK_SUBMIT_ARGS'] = '--packages org.apache.spark:spark-streaming-kafka-0-8_2.11:2.0.2 pyspark-shell'

#    Spark
from pyspark import SparkContext
#    Spark Streaming
from pyspark.streaming import StreamingContext
#    Kafka
from pyspark.streaming.kafka import KafkaUtils
#    json parsing
import json

sc = SparkContext(appName="PythonSparkStreamingKafka")
sc.setLogLevel("WARN")
ssc = StreamingContext(sc, 10)

kafkaStream = KafkaUtils.createDirectStream(ssc, ['twitter'], {'bootstrap.servers': '172.17.0.5:29092'})
parsed = kafkaStream.map(lambda v: json.loads(v[1]))
parsed.count().map(lambda x:'Tweets in this batch: %s' % x).pprint()
authors_dstream = parsed.map(lambda tweet: tweet['User']['ScreenName'])
author_counts = authors_dstream.countByValue()
author_counts.pprint()

ssc.start()
ssc.awaitTermination()

```


### Some Reading
https://spark.apache.org/docs/2.2.0/streaming-kafka-0-8-integration.html

https://spark.apache.org/docs/latest/streaming-programming-guide.html#linking

https://spark.apache.org/docs/2.2.0/structured-streaming-kafka-integration.html

https://spark.apache.org/docs/latest/streaming-kafka-0-10-integration.html  (latest)



 