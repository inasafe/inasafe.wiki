# Overview

Please see [Service Directory](Service-Directory) for an overview of all running services.

This page describes how to setup and deploy a fresh instance of the nightly development snapshot builder for InaSAFE. The service runs as a docker container and is stateless. It contains a cron job which runs a bash script that will check out the latest version of InaSAFE develop branch, build a package and place it in a directory which is published via a second container running nginx.

# Pre-requisites

We assume the following:

* user doing configuration has sudo rights
* user doing configuration is in the docker group
* ``git`` is installed on the host
* ``nginx`` is installed on the host
* ``docker`` is installed on the host 
* ``docker-compose`` is installed on the host 

# Setup procedure

```
sudo mkdir /home/data
sudo chgrp docker /home/data
cd /home/data
git clone git://github.com/AIFDR/nightly.inasafe.org.git
cd nightly.inasafe.org
docker-compose up -d
cd /etc/nginx/sites-enabled
ln -s /home/data/nightly.inasafe.org/nightly.inasafe.org.nginx.conf .
sudo nginx -t
```

If the final command above shows the nginx configuration is without errors then do:

```
sudo /etc/init.d/nginx reload
```

# Validation

When running correctly the service will generate a simple web page like this:

```
This is the InaSAFE Nightly Build repo last build at : Mon Sep 7 07:44:54 SAST 2015
```

In addition the service should be available as a custom plugin repository as described on [this page](Nightly Builds).

# Backups

This service is stateless - no backups need to be made. If it needs to be redeployed on a new server, simply follow the procedure described above and wait for the first package build to trigger.

# Restoring from backups

No backup restore is needed.