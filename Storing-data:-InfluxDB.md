# InfluxDB

## Install and run on your server

    docker run -d -i -t \
      -p 8086:8086 \
      -p 8083:8083 \
      -p 25826:25826 \
      --name influxdb hervenicol/influxdb:0.8.8



Mapped ports:
* __8086__ for the API
* __8083__ for the web interface
* __25826__ for collectd

## Create "collectd" database on influxdb

Check that influxdb is started and listening with a simple request

    wget -q -O- -w 5 "http://localhost:8086/db/site_dev/users?u=root&p=root"

Then create the database

    wget -q -O- -w 5 "http://localhost:8086/db?u=root&p=root" --post-data '{"name": "collectd"}'


## stop / start

Can be done this way:

    docker stop influxdb
    docker start influxdb