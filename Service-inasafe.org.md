# Overview

Please see [Service Directory](Service-Directory) for an overview of all running services.

This page describes how to setup and deploy a fresh instance of the 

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
sudo mkdir /data
sudo chgrp docker /data
cd /data
git clone git://github.com/AIFDR/inasafe.org.git
cd inasafe.org
docker-compose up -d
cd /etc/nginx/sites-enabled
sudo ln -s /data/inasafe.irg/inasafe.org.nginx.conf .

sudo nginx -t
```

If the final command above shows the nginx configuration is without errors then do:

```
sudo /etc/init.d/nginx reload
```

# Validation

When running correctly the service will **(add description here of how you can know the service is running correctly)**.


# Backups

To create nightly backups, add the following line to the crontab:

```
0 22 * * * cd /data/inasafe.org && make dbbackup && make wpbackup
```

Backups will be placed in the ``backups`` directory using the scheme:

```
<backup folder>/<year>/<month>/<day><month><year>.sql
<backup folder>/<year>/<month>/<day><month><year>.wp-content-backup.tar.gz
```

# Restoring from backups

Retrieve a copy of the most recent backups. 

1) Move the latest sql backup into the backups directory as ``wordpress.sql`` and then run ``make dbrestore``.
2) Extract the latest wp-content folder, replacing the wp-content folder.