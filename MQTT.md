https://mosquitto.org/
https://mosquitto.org/man/mqtt-7.html

```
brew install mosquitto
#brew services start mosquitto
mosquitto -c /usr/local/etc/mosquitto/mosquitto.conf
```

```
mosquitto_sub -t topic/state
mosquitto_pub -t topic/state -m "Hello World"
```

http://test.mosquitto.org/

```
mosquitto_sub -h test.mosquitto.org -t "#" -v
```

http://www.eclipse.org/paho/
https://pypi.org/project/paho-mqtt/
