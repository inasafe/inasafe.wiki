# Overview

This is the service description for http://changelog.inasafe.org. The changelog site provides a platform for creating 'visual changelogs' for each InaSAFE release. Please see [Service Directory](Service-Directory) for an overview of all running services.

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

```
sudo mkdir /home/data
sudo chgrp docker /home/data
cd /home/data
git clone git://github.com/kartoza/projecta.git changelog.inasafe.org
cd changelog.inasafe.org/deployment
cp docker-prod/71-apt-cacher-ng.template docker-prod/71-apt-cacher-ng
sudo chmod -R 0700 pg/
docker-compose up -d db
make web
make collectstatic
```

After coming up the service shoudl be running with these docker containers:

```
timlinux@docker:/data/changelog.inasafe.org/deployment⟫ dps
CONTAINER ID        IMAGE                       COMMAND                CREATED             STATUS              PORTS                                      NAMES
d1fd7bbc530c        kartoza/pg-backup           "/start.sh"            38 seconds ago      Up 36 seconds                                                  projecta_dbbackups_1        
7d32dfa2bdcf        nginx                       "nginx -g 'daemon of   40 seconds ago      Up 38 seconds       80/tcp, 443/tcp, 0.0.0.0:61200->8080/tcp   projecta_web_1              
db0201792ab5        projecta_uwsgi              "uwsgi --ini /uwsgi.   41 seconds ago      Up 39 seconds       8080/tcp                                   projecta_uwsgi_1            
e93b3b493c0a        catatnight/postfix          "/bin/sh -c '/opt/in   5 minutes ago       Up 5 minutes                                                   projecta_smtp_1             
97dcd784c34e        kartoza/postgis:9.4-2.1     "/bin/sh -c /start-p   5 minutes ago       Up 5 minutes        5432/tcp                                   projecta_db_1 
```

Now restore existing dump and media folder - copy the latest backup to ``deployment/backups/latest.dmp`` 

```
sudo mv /tmp/media/* media/
sudo chown -R www-data.www-data media/
sudo cp changelog.7September2015.dmp backups/latest.dmp
make dbrestore
```

Next deploy under nginx:

```
cd /etc/nginx/sites-enabled
sudo ln -s /home/data/changelog.inasafe.org/deployment/projecta.nginx.conf changelog.inasafe.org.nginx.conf
sudo nginx -t
```

If the final command above shows the nginx configuration is without errors then do:

```
sudo /etc/init.d/nginx reload
```

# DNS

Add / alter your DNS so that the ``changelog.inasafe.org`` record points to:

```
5.9.160.107
```

# Validation

When running correctly the service will be available at http://changelog.inasafe.org 


# Backups

To create nightly backups, add the following line to the crontab:

```
0 22 * * * cd /home/data/changelog.inasafe.org/deployment && make dbbackup
```

# Restoring from backups

Copy the backup you want to restore to ``backups/latest.dmp`` then do:

```
make dbrestore
```