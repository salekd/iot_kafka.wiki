MQTT (MQ Telemetry Transport) is a machine-to-machine (M2M)/"Internet of Things" connectivity protocol.

http://mqtt.org/



***
### Mosquitto

https://mosquitto.org/

https://mosquitto.org/man/mqtt-7.html

```
brew install mosquitto
#brew services start mosquitto
#mosquitto -c /usr/local/etc/mosquitto/mosquitto.conf
/usr/local/sbin/mosquitto -c /usr/local/etc/mosquitto/mosquitto.conf
```

```
1531390012: mosquitto version 1.4.14 (build date 2017-10-22 16:34:39+0100) starting
1531390012: Config loaded from /usr/local/etc/mosquitto/mosquitto.conf.
1531390012: Opening ipv6 listen socket on port 1883.
1531390012: Opening ipv4 listen socket on port 1883.
```

```
mosquitto_sub -t sensor/temperature
mosquitto_pub -t sensor/temperature -m 42
```

Publicly available Mosquitto MQTT server/broker: http://test.mosquitto.org/

```
mosquitto_sub -h test.mosquitto.org -t "#" -v
mosquitto_sub -h test.mosquitto.org -t "salekd/iot_kafka/plant_monitor" -v
```


***
### Eclipse Paho

Implementation of MQTT and MQTT_SN protocols: http://www.eclipse.org/paho/

Eclipse Paho MQTT Python client library: https://pypi.org/project/paho-mqtt/
