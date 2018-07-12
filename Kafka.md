### Confluent

https://www.confluent.io/product/confluent-open-source/

https://www.confluent.io/product/connectors/

https://www.confluent.io/blog/a-comprehensive-open-source-rest-proxy-for-kafka/

https://www.confluent.io/blog/introduction-to-apache-kafka-for-python-programmers/

https://docs.confluent.io/current/quickstart/cos-quickstart.html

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
#schema-registry-start /Users/davids/confluent-4.1.1/etc/schema-registry/schema-registry.properties
#kafka-rest-start
confluent start
```

https://docs.confluent.io/current/kafka-rest/docs/intro.html

https://github.com/confluentinc/confluent-kafka-python



***
### jq

https://stedolan.github.io/jq/

```
brew install jq
```