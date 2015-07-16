# collectd

## Install on your server

Debian-based distribution:

    apt-get install collectd

Fedora:

    dnf install collectd

Redhat-based:

    yum install collectd

## Configure

### Influxdb connexion

Enable and configure the __network__ plugin, in __/etc/collectd/collectd.conf__:

    LoadPlugin network
    
    <Plugin network>
      Server "127.0.0.1" "8096"
    </Plugin>