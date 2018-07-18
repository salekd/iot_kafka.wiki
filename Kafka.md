http://kafka.apache.org/



***
### Confluent

https://www.confluent.io/product/confluent-open-source/

Source and sink connectors: https://www.confluent.io/product/connectors/

Quickstart: https://docs.confluent.io/current/quickstart/cos-quickstart.html

Example usage of REST Proxy for Kafka:
* https://docs.confluent.io/current/kafka-rest/docs/intro.html
* https://www.confluent.io/blog/a-comprehensive-open-source-rest-proxy-for-kafka/

Producers and consumers in Python:
* https://github.com/confluentinc/confluent-kafka-python
* https://www.confluent.io/blog/introduction-to-apache-kafka-for-python-programmers/

```
brew install librdkafka
xcode-select --install
pip install confluent-kafka
pip install confluent-kafka[avro]
```

```
export PATH="/Users/davids/confluent-4.1.1/bin:$PATH"
```

```
mkdir /Users/davids/confluent-4.1.1/var
export CONFLUENT_CURRENT=/Users/davids/confluent-4.1.1/var
```

```
#zookeeper-server-start /Users/davids/confluent-4.1.1/etc/kafka/zookeeper.properties
#kafka-server-start /Users/davids/confluent-4.1.1/etc/kafka/server.properties
#kafka-rest-start /Users/davids/confluent-4.1.1/etc/kafka-rest/kafka-rest.properties
#schema-registry-start /Users/davids/confluent-4.1.1/etc/schema-registry/schema-registry.properties
confluent start
```



***
### Avro

https://avro.apache.org/

Comparison of different data formats: https://medium.com/@stephane.maarek/introduction-to-schemas-in-apache-kafka-with-the-confluent-schema-registry-3bf55e401321



***
### jq

https://stedolan.github.io/jq/

```
brew install jq
```