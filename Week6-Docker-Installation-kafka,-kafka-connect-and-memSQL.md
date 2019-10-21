Date: Oct 7 - Oct 11

# Installation of Confluent Kafka:
https://docs.confluent.io/current/quickstart/cos-docker-quickstart.html

Clone the git repo and go to directory: examples/cp-all-in-one and modify docker-compose.yml file.
```
---
version: '2'
services:
  zookeeper:
    image: confluentinc/cp-zookeeper:5.3.1
    hostname: zookeeper
    container_name: zookeeper
    ports:
      - "2181:2181"
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000

  broker:
    image: confluentinc/cp-enterprise-kafka:5.3.1
    hostname: broker
    container_name: broker
    depends_on:
      - zookeeper
    ports:
      - "29092:29092"
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: 'zookeeper:2181'
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://broker:29092,PLAINTEXT_HOST://localhost:9092
      KAFKA_METRIC_REPORTERS: io.confluent.metrics.reporter.ConfluentMetricsReporter
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      CONFLUENT_METRICS_REPORTER_BOOTSTRAP_SERVERS: broker:29092
      CONFLUENT_METRICS_REPORTER_ZOOKEEPER_CONNECT: zookeeper:2181
      CONFLUENT_METRICS_REPORTER_TOPIC_REPLICAS: 1
      CONFLUENT_METRICS_ENABLE: 'true'
      CONFLUENT_SUPPORT_CUSTOMER_ID: 'anonymous'

  schema-registry:
    image: confluentinc/cp-schema-registry:5.3.1
    hostname: schema-registry
    container_name: schema-registry
    depends_on:
      - zookeeper
      - broker
    ports:
      - "8081:8081"
    environment:
      SCHEMA_REGISTRY_HOST_NAME: schema-registry
      SCHEMA_REGISTRY_KAFKASTORE_CONNECTION_URL: 'zookeeper:2181'

  connect:
    image: cnfldemos/kafka-connect-datagen:0.1.3-5.3.1
    hostname: connect
    container_name: connect
    depends_on:
      - zookeeper
      - broker
      - schema-registry
    ports:
      - "8083:8083"
    environment:
      CONNECT_BOOTSTRAP_SERVERS: 'broker:29092'
      CONNECT_REST_ADVERTISED_HOST_NAME: connect
      CONNECT_REST_PORT: 8083
      CONNECT_GROUP_ID: compose-connect-group
      CONNECT_CONFIG_STORAGE_TOPIC: docker-connect-configs
      CONNECT_CONFIG_STORAGE_REPLICATION_FACTOR: 1
      CONNECT_OFFSET_FLUSH_INTERVAL_MS: 10000
      CONNECT_OFFSET_STORAGE_TOPIC: docker-connect-offsets
      CONNECT_OFFSET_STORAGE_REPLICATION_FACTOR: 1
      CONNECT_STATUS_STORAGE_TOPIC: docker-connect-status
      CONNECT_STATUS_STORAGE_REPLICATION_FACTOR: 1
      CONNECT_KEY_CONVERTER: org.apache.kafka.connect.storage.StringConverter
      CONNECT_VALUE_CONVERTER: io.confluent.connect.avro.AvroConverter
      CONNECT_VALUE_CONVERTER_SCHEMA_REGISTRY_URL: http://schema-registry:8081
      CONNECT_INTERNAL_KEY_CONVERTER: "org.apache.kafka.connect.json.JsonConverter"
      CONNECT_INTERNAL_VALUE_CONVERTER: "org.apache.kafka.connect.json.JsonConverter"
      CONNECT_ZOOKEEPER_CONNECT: 'zookeeper:2181'
      # CLASSPATH required due to CC-2422
      CLASSPATH: /usr/share/java/monitoring-interceptors/monitoring-interceptors-5.3.1.jar
      CONNECT_PRODUCER_INTERCEPTOR_CLASSES: "io.confluent.monitoring.clients.interceptor.MonitoringProducerInterceptor"
      CONNECT_CONSUMER_INTERCEPTOR_CLASSES: "io.confluent.monitoring.clients.interceptor.MonitoringConsumerInterceptor"
      CONNECT_PLUGIN_PATH: "/usr/share/java,/usr/share/confluent-hub-components"
      CONNECT_LOG4J_LOGGERS: org.apache.zookeeper=ERROR,org.I0Itec.zkclient=ERROR,org.reflections=ERROR
    volumes:
      - /home/milan/Documents/DataStreamingWithKafkaAndSpark/jars:/etc/kafka-connect/jars
      
  control-center:
    image: confluentinc/cp-enterprise-control-center:5.3.1
    hostname: control-center
    container_name: control-center
    depends_on:
      - zookeeper
      - broker
      - schema-registry
      - connect
      - ksql-server
    ports:
      - "9021:9021"
    environment:
      CONTROL_CENTER_BOOTSTRAP_SERVERS: 'broker:29092'
      CONTROL_CENTER_ZOOKEEPER_CONNECT: 'zookeeper:2181'
      CONTROL_CENTER_CONNECT_CLUSTER: 'connect:8083'
      CONTROL_CENTER_KSQL_URL: "http://ksql-server:8088"
      CONTROL_CENTER_KSQL_ADVERTISED_URL: "http://localhost:8088"
      CONTROL_CENTER_SCHEMA_REGISTRY_URL: "http://schema-registry:8081"
      CONTROL_CENTER_REPLICATION_FACTOR: 1
      CONTROL_CENTER_INTERNAL_TOPICS_PARTITIONS: 1
      CONTROL_CENTER_MONITORING_INTERCEPTOR_TOPIC_PARTITIONS: 1
      CONFLUENT_METRICS_TOPIC_REPLICATION: 1
      PORT: 9021

  ksql-server:
    image: confluentinc/cp-ksql-server:5.3.1
    hostname: ksql-server
    container_name: ksql-server
    depends_on:
      - broker
      - connect
    ports:
      - "8088:8088"
    environment:
      KSQL_CONFIG_DIR: "/etc/ksql"
      KSQL_LOG4J_OPTS: "-Dlog4j.configuration=file:/etc/ksql/log4j-rolling.properties"
      KSQL_BOOTSTRAP_SERVERS: "broker:29092"
      KSQL_HOST_NAME: ksql-server
      KSQL_LISTENERS: "http://0.0.0.0:8088"
      KSQL_CACHE_MAX_BYTES_BUFFERING: 0
      KSQL_KSQL_SCHEMA_REGISTRY_URL: "http://schema-registry:8081"
      KSQL_PRODUCER_INTERCEPTOR_CLASSES: "io.confluent.monitoring.clients.interceptor.MonitoringProducerInterceptor"
      KSQL_CONSUMER_INTERCEPTOR_CLASSES: "io.confluent.monitoring.clients.interceptor.MonitoringConsumerInterceptor"

  ksql-cli:
    image: confluentinc/cp-ksql-cli:5.3.1
    container_name: ksql-cli
    depends_on:
      - broker
      - connect
      - ksql-server
    entrypoint: /bin/sh
    tty: true

  ksql-datagen:
    # Downrev ksql-examples to 5.1.2 due to DEVX-798 (work around issues in 5.2.0)
    image: confluentinc/ksql-examples:5.3.1
    hostname: ksql-datagen
    container_name: ksql-datagen
    depends_on:
      - ksql-server
      - broker
      - schema-registry
      - connect
    command: "bash -c 'echo Waiting for Kafka to be ready... && \
                       cub kafka-ready -b broker:29092 1 40 && \
                       echo Waiting for Confluent Schema Registry to be ready... && \
                       cub sr-ready schema-registry 8081 40 && \
                       echo Waiting a few seconds for topic creation to finish... && \
                       sleep 11 && \
                       tail -f /dev/null'"
    environment:
      KSQL_CONFIG_DIR: "/etc/ksql"
      KSQL_LOG4J_OPTS: "-Dlog4j.configuration=file:/etc/ksql/log4j-rolling.properties"
      STREAMS_BOOTSTRAP_SERVERS: broker:29092
      STREAMS_SCHEMA_REGISTRY_HOST: schema-registry
      STREAMS_SCHEMA_REGISTRY_PORT: 8081

  rest-proxy:
    image: confluentinc/cp-kafka-rest:5.3.1
    depends_on:
      - zookeeper
      - broker
      - schema-registry
    ports:
      - 8082:8082
    hostname: rest-proxy
    container_name: rest-proxy
    environment:
      KAFKA_REST_HOST_NAME: rest-proxy
      KAFKA_REST_BOOTSTRAP_SERVERS: 'broker:29092'
      KAFKA_REST_LISTENERS: "http://0.0.0.0:8082"
      KAFKA_REST_SCHEMA_REGISTRY_URL: 'http://schema-registry:8081'

```



Make sure the docker-compose is installed.

https://linuxize.com/post/how-to-install-and-use-docker-compose-on-ubuntu-18-04/

Go to the directory where your docker-compose.yml file is and run the command:
```
docker-compose up -d --build
```

# Installing memSQL in docker
Follow this link:

https://docs.memsql.com/v6.8/guides/deploy-memsql/self-managed/memsql-tools/single-host/docker/step-1/

```
docker run -i --init \
    --name memsql-ciab \
    -e LICENSE_KEY=$LICENSE_KEY \
    -p 3306:3306 -p 8080:8080 \
    -v memsql:/memsql \
    memsql/cluster-in-a-box
```

# Kafka Connector for twitter:
For twitter: First, we need to generate APIs keys. Apply here: https://apps.twitter.com for developer access. We have to follow the instructions provided by them.

Download Connector:

https://www.confluent.io/hub/jcustenborder/kafka-connect-twitter

Extract the folder, the lib folder inside contains all the jars files we need. Copy that file and paste in the location which is mapped to the container while installing Kafka connect. In our case it's
`
 volumes:
      - /home/milan/Documents/DataStreamingWithKafkaAndSpark/jars:/etc/kafka-connect/jars
`
Create a topic named 'twitter'. You can go to control center http://0.0.0.0:9021 and create one from there easily.

Create a json file and paste this:
```
{
 "name": "twitter_source_connector",
 "config": {
   "connector.class": "com.github.jcustenborder.kafka.connect.twitter.TwitterSourceConnector",
   "twitter.oauth.accessToken": "YOUR_TOKEN",
   "twitter.oauth.consumerSecret": "SECRET_KEY",
   "twitter.oauth.consumerKey": "CONSUMER_KEY",
   "twitter.oauth.accessTokenSecret": "ACCESS_TOKEN_SECRET",
   "kafka.delete.topic": "twitter_delete",
   "value.converter": "org.apache.kafka.connect.json.JsonConverter",
   "key.converter": "org.apache.kafka.connect.json.JsonConverter",
   "value.converter.schemas.enable": false,
   "key.converter.schemas.enable": false,
   "kafka.status.topic": "twitter",
   "process.deletes": true,
   "filter.keywords": "wildcats, villanova university"
 }
}
```
Save this file as twitterSourceConnector.json.

Goto command line and enter:
```
curl -d @twitterSourceConnector.json -H "Content-Type: application/json" -X POST http://localhost:8083/connectors
```
Replace @twitterSourceConnector.json with the directory of yours which contains that file.

# Test
Create a kafka consumer that listens to the topic 'twitter' that you have created earlier.
```
docker-compose exec broker kafka-console-consumer --bootstrap-server localhost:29092 --topic twitter --from-beginning
```
Remember, you have to go to the directory which contains our docker-compose.yml file to run this command.

If everythings is ok, we should see the data from twitter directly.
```
student@student-Latitude-E5250:~/Documents/examples/cp-all-in-one$ sudo docker-compose exec broker kafka-console-consumer --bootstrap-server localhost:29092 --topic twitter --from-beginning
{"CreatedAt":1571701448000,"Id":1186427983432736769,"Text":"The Wildcats are leaving JF Webb with an 11-2 victory. We are back in action Wednesday at South Granville and Thursday we return home against Warren County. #BunnSoccer #hsotscores","Source":"<a href=\"http://twitter.com/download/iphone\" rel=\"nofollow\">Twitter for iPhone</a>","Truncated":true,"InReplyToStatusId":-1,"InReplyToUserId":-1,"InReplyToScreenName":null,"GeoLocation":null,"Place":null,"Favorited":false,"Retweeted":false,"FavoriteCount":0,"User":{"Id":1156947297399398400,"Name":"Bunn Wildcats F.C.","ScreenName":"BHSWildcatsFC","Location":"Bunn, NC","Description":"The official Twitter home of Bunn Wildcats Football Club. Representing both the mens’ and womens’ soccer teams at Bunn High School. #GoCatsGo","ContributorsEnabled":false,"ProfileImageURL":"http://pbs.twimg.com/profile_images/1163601928091250688/OX6xKh0c_normal.jpg","BiggerProfileImageURL":"http://pbs.twimg.com/profile_images/1163601928091250688/OX6xKh0c_bigger.jpg","MiniProfileImageURL":"http://pbs.twimg.com/profile_images/1163601928091250688/OX6xKh0c_mini.jpg","OriginalProfileImageURL":"http://pbs.twimg.com/profile_images/1163601928091250688/OX6xKh0c.jpg","ProfileImageURLHttps":"https://pbs.twimg.com/profile_images/1163601928091250688/OX6xKh0c_normal.jpg","BiggerProfileImageURLHttps":"https://pbs.twimg.com/profile_images/1163601928091250688/OX6xKh0c_bigger.jpg","MiniProfileImageURLHttps":"https://pbs.twimg.com/profile_images/1163601928091250688/OX6xKh0c_mini.jpg","OriginalProfileImageURLHttps":"https://pbs.twimg.com/profile_images/1163601928091250688/OX6xKh0c.jpg","DefaultProfileImage":false,"URL":null,"Protected":false,"FollowersCount":68,"ProfileBackgroundColor":"F5F8FA","ProfileTextColor":"333333","ProfileLinkColor":"1DA1F2","ProfileSidebarFillColor":"DDEEF6","ProfileSidebarBorderColor":"C0DEED","ProfileUseBackgroundImage":true,"DefaultProfile":true,"ShowAllInlineMedia":false,"FriendsCount":28,"CreatedAt":1564672705000,"FavouritesCount":15,"UtcOffset":-1,"TimeZone":null,"ProfileBackgroundImageURL":"","ProfileBackgroundImageUrlHttps":"","ProfileBannerURL":"https://pbs.twimg.com/profile_banners/1156947297399398400/1565277444/web","ProfileBannerRetinaURL":"https://pbs.twimg.com/profile_banners/1156947297399398400/1565277444/web_retina","ProfileBannerIPadURL":"https://pbs.twimg.com/profile_banners/1156947297399398400/1565277444/ipad","ProfileBannerIPadRetinaURL":"https://pbs.twimg.com/profile_banners/1156947297399398400/1565277444/ipad_retina","ProfileBannerMobileURL":"https://pbs.twimg.com/profile_banners/1156947297399398400/1565277444/mobile","ProfileBannerMobileRetinaURL":"https://pbs.twimg.com/profile_banners/1156947297399398400/1565277444/mobile_retina","ProfileBackgroundTiled":false,"Lang":null,"StatusesCount":47,"GeoEnabled":false,"Verified":false,"Translator":false,"ListedCount":0,"FollowRequestSent":false,"WithheldInCountries":[]},"Retweet":false,"Contributors":[],"RetweetCount":0,"RetweetedByMe":false,"CurrentUserRetweetId":-1,"PossiblySensitive":false,"Lang":"en","WithheldInCountries":[],"HashtagEntities":[{"Text":"BunnSoccer","Start":157,"End":168},{"Text":"hsotscores","Start":169,"End":180}],"UserMentionEntities":[],"MediaEntities":[],"SymbolEntities":[],"URLEntities":[]}
```
