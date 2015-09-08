# Overview

Please see [Service Directory](Service-Directory) for an overview of all running services.

This page describes how to setup and deploy a fresh instance of the OSM downloader service which is used as a backend for the InaSAFE OSM downloader tool. This service is stateless and acts as a proxy, forwarding requests to the OSM overpass API. The request responses are loaded into a PostGIS database, cleaned up on the server (e.g. so that roads and buildings use consistent type classifications) and then returned to the user as a zipped up shapefile. The returned zip also includes ready-to-use InaSAFE keyword metadata and QGIS ``.qml`` styles.

# Pre-requisites

We assume the following:

* user doing configuration has sudo rights
* user doing configuration is in the docker group
* ``git`` is installed on the host
* ``nginx`` is installed on the host
* ``docker`` is installed on the host 
* ``docker-compose`` is installed on the host 

**Add any other assumptions above.**

# Setup procedure

Add a list of bash commands here used to successfully setup and configure the service.

```
sudo mkdir /home/data
sudo chgrp docker /home/data
cd /home/data
git clone git://github.com/kartoza/osm-reporter.git 
cd osm-reporter
docker-compose up -d
cd /etc/nginx/sites-enabled
sudo ln -s /home/data/osm-reporter/osm.inasafe.org.nginx.conf .
```

Verify the docker jobs are running:

```
dps | grep osm
bf031e4093b3        kartoza/osm-reporter      "python server.py"     About a minute ago   Up About a minute   0.0.0.0:64000->8080/tcp         osmreporter_web_1           
a8b2dad2d344        kartoza/postgis:9.4-2.1   "/bin/sh -c /start-p   2 minutes ago        Up 2 minutes        5432/tcp                        osmreporter_db_1  
```

Now verify that nginx is properly configured:
```
sudo nginx -t
```

If the final command above shows the nginx configuration is without errors then do:

```
sudo /etc/init.d/nginx reload
```

# DNS

Using the DNS provider configuration panel - ensure that the osm subdomain is pointing to the production server at: ``5.9.160.107``


# Validation

When running correctly the service will be available at:

http://osm.inasafe.org/

The InaSAFE [unit tests](https://github.com/AIFDR/inasafe/blob/develop/safe/utilities/test/test_osm_downloader.py) for the osm downloader tool should work correctly.

# Backups

This service is stateless - no backups need to be made.

# Restoring from backups

No restore is needed to redeploy this service.