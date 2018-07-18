https://docs.influxdata.com/influxdb/v1.6/introduction/installation/

```
brew install influxdb
```

Change the default port in `/usr/local/etc/influxdb.conf` from 8088 to 8089, otherwise it will be in conflict with the default port of KSQL. Enable authentication.

```
bind-address = "127.0.0.1:8089"

[http]
  auth-enabled = true
```

```
influxd -config /usr/local/etc/influxdb.conf
influx
```

```
CREATE USER admin WITH PASSWORD 'admin' WITH ALL PRIVILEGES
```

```
influx -username admin -password "admin"
```