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

We run the service under apache as we have .htaccess magic to style the site directory listing.

```
docker up -d --restart=always --name=inasafe-btsync -v /btsync inasafe/btsync:latest btsync --config /btsync/btsync.conf --nodaemon
docker up -d --restart=always --name=inasafe-data --volumes-from=inasafe-btsync -p 8082:80 inasafe/data:latest /usr/sbin/apache2 -D FOREGROUND

sudo nginx -t


```

If the final command above shows the nginx configuration is without errors then do:

```
sudo /etc/init.d/nginx reload
```

# DNS

Describe here any DNS settings that need to be made for this service.

# Validation

When running correctly the service will **(add description here of how you can know the service is running correctly)**.


# Backups

**Include details here on how to ensure the service is backed up onto and offline backup environment.**

# Restoring from backups

**Include details here on how to restore the system to the state of the last nightly backups.**