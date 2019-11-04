Date: Sept 3 - Sept 7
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
