# InfluxDB

## Install and run on your server

    docker run -d -i -t -p 8086:8086 -p 8083:8083 --name influxdb hervenicol/influxdb:0.8.8

## stop / start

Can be done this way:

    docker stop influxdb
    docker start influxdb