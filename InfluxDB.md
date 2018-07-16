https://docs.influxdata.com/influxdb/v1.6/introduction/installation/

```
brew install influxdb
```

Change the default port in `/usr/local/etc/influxdb.conf` from 8088 to 8089, otherwise it will be in conflict with the default port of KSQL.

```
influxd -config /usr/local/etc/influxdb.conf
```