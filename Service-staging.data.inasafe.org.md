# Overview

The InaSAFE data service is a web site that hosts various public data sources for use in training. The site is published by a btsync share running in a docker container. Please see [Service Directory](Service-Directory) for an overview of all running services.

This page describes how to setup and deploy a fresh instance of the 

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

**NOTE:** This stuff is really old and needs to be migrated do docker-compose etc.

We run the service under apache as we have directory listing magic to style the site directory listing.

```
cd /home/web
git clone git://github.com/AIFDR/data.inasafe.org.git
cd data.inasafe.org
docker-compose up -d
```

You should see two services running now:

```
3fdbc90193cd        kartoza/btsync               "/start.sh"              About a minute ago   Up About a minute            8888/tcp, 55555/tcp                                  datainasafeorg_btsync_1
ef07245900e4        datainasafeorg_apache        "apache2 -DFOREGROUND"   About a minute ago   Up About a minute            0.0.0.0:8190->80/tcp                                 datainasafeorg_apache_1
```


```
cd /etc/nginx/sites-enabled
sudo ln -s /home/web/data.inasafe.org/data.inasafe.org.nginx.conf .

sudo nginx -t
```

If the final command above shows the nginx configuration is without errors then do:

```
sudo /etc/init.d/nginx reload
```

# DNS

The following DNS entry is used for the service:

``staging.data.inasafe.org`` -> ``213.133.111.115``

# Validation

When running correctly the service will show a directory listing at http://data.inasafe.org

# Backups

The system is stateless, no backups are made - we currently rely on users making backups of their local copies of the btsync dir. We should change this in the future to make regular archives.

# Restoring from backups

Simply run the service again and it will sync from other peers.