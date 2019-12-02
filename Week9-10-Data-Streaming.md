Date: Nov 3 - Nov 7
# Data Streaming

## From Kafka to memSQL:

We created a database and table in memSQL. We used the SQL Editor of memSQL going on this link (http://0.0.0.0:8080).

```
DROP DATABASE IF EXISTS db_twitter;
CREATE DATABASE db_twitter;
USE db_twitter;


-- A table set up to receive raw data from Kafka.
CREATE TABLE tb_tweets(
    `Id` bigint(20) NOT NULL,
    `body` text,
    `retweet_count` int,
    `created` datetime NOT NULL,
    KEY(Id) USING CLUSTERED COLUMNSTORE,
    SHARD KEY(Id)
);

```

We created a pipeline to stream data from kafka:
```
CREATE PIPELINE twitter_pipeline
AS LOAD DATA KAFKA "172.17.0.4:29092/twitter"
WITH TRANSFORM ('http://172.19.0.1:12345/transform.py', '','')
SKIP ALL ERRORS
INTO TABLE `tb_tweets`
(Id, body, retweet_count, created);

START PIPELINE twitter_pipeline;

```

To list any errors in pipeline
```
Select ERROR_MESSAGE from information_schema.pipelines_errors
```
The transform.py code
```
#!/usr/bin/python
# encoding=utf8

import os
import struct
import sys
reload(sys)
sys.setdefaultencoding('utf8')
from datetime import datetime
import json

binary_stdin = sys.stdin if sys.version_info < (3, 0) else sys.stdin.buffer
binary_stderr = sys.stderr if sys.version_info < (3, 0) else sys.stderr.buffer
binary_stdout = sys.stdout if sys.version_info < (3, 0) else sys.stdout.buffer

def input_stream():
    """
        Consume STDIN and yield each record that is received from MemSQL
    """
    while True:
        byte_len = binary_stdin.read(8)
        if len(byte_len) == 8:
            byte_len = struct.unpack("L", byte_len)[0]
            result = binary_stdin.read(byte_len)
            yield result
        else:
            assert len(byte_len) == 0, byte_len
            return


def log(message):
    """
        Log an informational message to stderr which will show up in MemSQL in
        the event of transform failure.
    """
    binary_stderr.write(message + b"\n")


def emit(message):
    """
        Emit a record back to MemSQL by writing it to STDOUT.  The record
        should be formatted as JSON, Avro, or CSV as it will be parsed by
        LOAD DATA.
    """
    binary_stdout.write(message + b"\n")

log(b"Begin transform")

# We start the transform here by reading from the input_stream() iterator.
for data in input_stream():
    tweet = json.loads(data)
    Id = tweet["Id"]
    body = tweet["Text"]
    retweet_count = tweet["RetweetCount"] 
    created = datetime.now()
    out_record = (Id, body, retweet_count, created)
    
    out_str = "\t".join([str(field) for field in out_record])
    out = b"%s\n" % out_str
    # Since this is an identity transform we just emit what we receive.
    emit(out)

log(b"End transform")
```
For file server:
```
sudo npm install -g http-server
Go to the directory you want to share:
http-server -p 12345


```

## From Spark to memSQL
```
/**
 * 
 */
package com.grandChallenge.project.kafkaspark;

import java.io.Serializable;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.Collection;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.UUID;

import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.apache.spark.SparkConf;
import org.apache.spark.api.java.JavaPairRDD;
import org.apache.spark.streaming.Durations;
import org.apache.spark.streaming.api.java.JavaDStream;
import org.apache.spark.streaming.api.java.JavaInputDStream;
import org.apache.spark.streaming.api.java.JavaStreamingContext;
import org.apache.spark.streaming.kafka010.ConsumerStrategies;
import org.apache.spark.streaming.kafka010.KafkaUtils;
import org.apache.spark.streaming.kafka010.LocationStrategies;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.grandChallenge.project.kafkaspark.config.DatabaseConfig;

import scala.Tuple2;

/**
 * @author student
 *
 */
public class Consumer implements Serializable {
	private static final DateTimeFormatter dtf = DateTimeFormatter.ofPattern("yyyy/MM/dd HH:mm:ss");
	int id;
	Connection conn = null;
	Statement stmt = null;

	public Consumer(String sparkName, List<String> topicList, int threadsNum) throws InterruptedException, SQLException {
		SparkConf sparkConf = new SparkConf().setAppName(sparkName).setMaster("local[*]");
		JavaStreamingContext sc = new JavaStreamingContext(sparkConf, Durations.seconds(500));
		storeSparkToDatabase(topicList, threadsNum, sc);
	}

	private void storeSparkToDatabase(List<String> topicList, int threadsNum, JavaStreamingContext sc)
			throws InterruptedException, SQLException {
		Collection<String> topics = topicList;

		Map<String, Object> kafkaParams = new HashMap<>();
		kafkaParams.put("bootstrap.servers", "172.17.0.3:9092");
		kafkaParams.put("key.deserializer", StringDeserializer.class);
		kafkaParams.put("value.deserializer", StringDeserializer.class);
		kafkaParams.put("group.id", "use_a_separate_group_id_for_each_stream");
		kafkaParams.put("auto.offset.reset", "latest");
		kafkaParams.put("enable.auto.commit", false);

		JavaInputDStream<ConsumerRecord<String, String>> stream = KafkaUtils.createDirectStream(sc,
				LocationStrategies.PreferConsistent(),
				ConsumerStrategies.<String, String>Subscribe(topics, kafkaParams));

		JavaDStream<String> lines = stream.map(x -> x.value());
		lines.flatMap(HashTagsUtils::hashTagsFromTweet).mapToPair(hashTag -> new Tuple2<>(hashTag, 1))
				.reduceByKey(Integer::sum)

				.mapToPair(Tuple2::swap).foreachRDD(rrdd -> {

					System.out.println("\n\n\n---------------------------------------------------------------\n\n\n");
					List<Tuple2<Integer, String>> sorted;
					JavaPairRDD<Integer, String> counts = rrdd.sortByKey(false);
					sorted = counts.collect();
					Gson gson = new GsonBuilder().create();
					

					try {
						Class.forName(DatabaseConfig.JDBC_DRIVER);

						conn = DriverManager.getConnection(DatabaseConfig.DB_URL, DatabaseConfig.dbUserName,
								DatabaseConfig.dbUserPassword);
						 stmt = conn.createStatement();
						LocalDateTime dt = LocalDateTime.now();
						sorted.forEach(record -> {
							id = generateUniqueId();
							String sql = "Insert into tb_popularTweets(id, Tweet, Count, dt) values (" + id + ", \""
									+ record._2 + "\", " + record._1 + ", \"" + dtf.format(dt) +"\")";
							
							try {
								stmt.executeUpdate(sql);
							} catch (SQLException e) {
								// TODO Auto-generated catch block
								e.printStackTrace();
							}
							
						});
					} catch (Exception se) {
						se.printStackTrace();
					} finally {
						try {
							assert conn != null;
							conn.close();
						} catch (SQLException e) {
							e.printStackTrace();
						}
						try {
							conn.close();
						} catch (SQLException se) {
							se.printStackTrace();
						}
					}

					// System.out.println(String.format(" %s (%d)", record._2, record._1)));
				});

		
		sc.start();
		sc.awaitTermination();

	}

	public static int generateUniqueId() {
		UUID idOne = UUID.randomUUID();
		String str = "" + idOne;
		int uid = str.hashCode();
		String filterStr = "" + uid;
		str = filterStr.replaceAll("-", "");
		return Integer.parseInt(str);
	}

}

```