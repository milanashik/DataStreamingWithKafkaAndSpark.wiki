Date: Sept 2 - Sept 6, 2019

# Project backlog
  ## S1.1 Project Initialization
###        S1.1.1 Data Source Selection
For this project, we need a data source in order to stream it into our Kafka. We are going to use different data sources like twitter, stock data, etc.
There are different APIs available in the market for stock data. [Aplha Vantage](https://www.alphavantage.co/) is one of them.

For more details:
https://www.alphavantage.co/

Documentation:
https://www.alphavantage.co/documentation/

Another one that looks promising is CryptoCompare.

For more details:
https://min-api.cryptocompare.com/

Documentation:
https://min-api.cryptocompare.com/documentation

_Date:9/16/2019_

_For twitter:_
_First we need to generate APIs keys. Apply here: https://apps.twitter.com for developer access. We have to follow the instructions provided by them._


###        S1.1.2 Data Source Feasibility Study
We have to write a custom Kafka producer to read data from REST API and publish it into Kafka topics. Importing data from API to Kafka topics can be complex according to the nature of the APIs as we might have to deal with multiple requests, responses, endpoints, authentications, etc.

There are different Kafka connectors provided by different vendors. Confluent is one of the leading vendors. But we could not find any suitable Source connector to connect the REST APIs. Further researches are needed for finding the connector so we can easily stream data from APIs to Kafka topics.

Alternatively, we have other options to write the custom connector. But this might take time. There is documentation for this https://docs.confluent.io/current/connect/devguide.html#developing-a-simple-connector.

Also one example: https://github.com/pegerto/kafka-connect-http/blob/master/stock_price.json

Finding the right and efficient connector or writing a custom connector will be a challenge for this project.

_Date:9/16/2019_

_For twitter:_
_Confluent provides a connector._

_Link: https://www.confluent.io/hub/jcustenborder/kafka-connect-twitter_

###        S1.1.3 Test Data Source
We have to get the API keys before using these APIs. For personal use, it's free. All we need to do is signup.
We can use Postman to request the APIs and get the response. 

![](https://github.com/milanashik/DataStreamingWithKafkaAndSpark/blob/master/screenshots/1.png)
![](https://github.com/milanashik/DataStreamingWithKafkaAndSpark/blob/master/screenshots/2.png)

Example of how we can use CryptoCompare:
https://github.com/cryptoqween/cryptoqween.github.io

_Date:9/16/2019_

_Conclusion:_
_First we are going to use Twitter as our data source._