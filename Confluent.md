https://www.confluent.io/product/confluent-open-source/

https://www.confluent.io/product/connectors/

https://www.confluent.io/blog/a-comprehensive-open-source-rest-proxy-for-kafka/

https://www.confluent.io/blog/introduction-to-apache-kafka-for-python-programmers/

https://docs.confluent.io/current/quickstart/cos-quickstart.html

```
brew install librdkafka
xcode-select --install
pip install confluent-kafka
```

```
export PATH="/Users/davids/confluent-4.1.1/bin:$PATH"
```

```
#zookeeper-server-start /Users/davids/confluent-4.1.1/etc/kafka/zookeeper.properties
#kafka-server-start /Users/davids/confluent-4.1.1/etc/kafka/server.properties
#schema-registry-start /Users/davids/confluent-4.1.1/etc/schema-registry/schema-registry.properties
#kafka-rest-start
confluent start
```

https://docs.confluent.io/current/kafka-rest/docs/intro.html
