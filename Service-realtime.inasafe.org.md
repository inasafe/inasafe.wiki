# Overview

Please see [Service Directory](Service-Directory) for an overview of all running services.

This page describes how to setup and deploy a fresh instance of the InaSAFE Realtime. InaSAFE Realtime is a **critical** service that process shakemaps provided by BMKG, generate analysis reports and also host the report, so it can be used by BNPB. InaSAFE Realtime currently only works with shake data and operates in almost realtime frequency. This service can also displays a map that contains markers to show where the shakes happen. Users can also filter out results based on date and magnitude of the shakes.

# Pre-requisites

We assume the following:

* user doing configuration has sudo rights
* user doing configuration is in the docker group
* ``git`` is installed on the host
* ``nginx`` is installed on the host
* ``docker`` is installed on the host 
* ``docker-compose`` is installed on the host 

# Setup procedure

InaSAFE Realtime is a two part service. The first one is used as API endpoint/REST server and also displays the shake data as map and table. The second one is used as the shake data entry point (for the shake providers to push data) and where the report generation happens. It is recommended to deploy the REST server first, then the processor.

1. InaSAFE Realtime REST Server setup

```
sudo mkdir /home/data
sudo chgrp docker /home/data
cd /home/data
git clone git://github.com/AIFDR/inasafe-django.git
cd inasafe-django/deployment
make deploy
pushd /etc/nginx/sites-enabled
sudo ln -s /home/data/inasafe-django/deployment/inasafe-django.nginx.conf .
popd # will be back to /data/inasafe-django/deployment

sudo nginx -t
```

Next, we need to create a superuser account and an account for the REST user
```
# Assume that you are in /home/data/inasafe-django/deployment
cd /home/data/inasafe-django/deployment
make shell
# will be moved to root@uwsgi shell in docker container
./manage.py createsuperuser # create super user
exit # exit container shell
```

It will execute a command prompt, to create a superuser. Supply the necessary email, name, and password. Don't forget to store the password somewhere safe. This superuser account can be used to go to django admin area of inasafe-django (in the inasafe-django-admin subdomain), which then can be used to create a user. If you add the user to 'Realtime REST User' Group, then it can have necessary permission to use modifiable REST API. To create a Realtime User using manage command, use this command:

```
# Assume that you are in /home/data/inasafe-django/deployment
cd /home/data/inasafe-django/deployment
make shell
# will be moved to root@uwsgi shell in docker container
./manage.py createrealtimeuser # create realtime user
exit # exit container shell
```

Use this command to reload nginx and make the service redirected with nginx:

```
sudo /etc/init.d/nginx reload
```

2. InaSAFE Realtime Processor Setup

```
sudo mkdir /home/data
sudo chgrp docker /home/data
cd /home/data
git clone git://github.com/AIFDR/docker-realtime-orchestration.git
cd docker-realtime-orchestration/deployment
cp docker-inasafe/realtime-rest.env.template docker-inasafe/realtime-rest.env
cp docker-inasafe/realtime-rest.env.template docker-inasafe/realtime-rest-dev.env
make build
make deploy
```

Modify docker-inasafe/realtime-rest.env according to the location of Realtime REST server.
By using this configuration, the file should have a content like this:

```
INASAFE_REALTIME_REST_URL=http://5.9.160.107:61100/realtime/api/v1/
INASAFE_REALTIME_REST_USER=test@realtime.inasafe.org
INASAFE_REALTIME_REST_PASSWORD=t3st4ccount
INASAFE_REALTIME_REST_LOGIN_URL=http://5.9.160.107:61100/realtime/api-auth/login/
INASAFE_REALTIME_SHAKEMAP_HOOK_URL=http://5.9.160.107:61100/realtime/api/v1/indicator/notify_shakemap_push
```
This service will just needs to be run every minute. We set up crontab for this

```
crontab -l # run this using user in realtime unix group
```

Paste this cronjob entry
```
# PATH to find docker-compose
PATH=/usr/local/bin:/usr/bin:/bin:/usr/local/sbin:/usr/sbin:/sbin
# This is for Realtime processor. Scheduled minutely
* * * * * cd /data/docker-realtime-orchestration && make inasafe
```

# DNS

Using the DNS provider configuration panel - ensure that the realtime subdomain is pointing to the production server at: 5.9.160.107.

# Validation

When running correctly the service will be able to be accessed at realtime.inasafe.org. If you look at indicator tabs, it will show the estimate state of the running service

# Backups

Backups of Realtime REST server is located in 

```
/data/inasafe-django/deployment/pg/dbbackup/backups
```

Backups are organized in the form:

```
<year>/<month>/realtime_gis.<day>-<month>-<year>.dmp
```

Backup service is already included in the inasafe-django deployment as a docker service. It will ran nightly.

# Restoring from backups

Backup service is already included in the inasafe-django deployment as a docker service.

```
docker exec -it inasafedjango_dbbackup_1 /bin/bash # connect to relevant docker service
# it will redirect to container root@pg-backups shell
# you can find dumps in /backups folder
pg_restore -c -d gis <path to desired backup folder>
```

The last command will drop the current database and load the content from the dump. Sometimes it will show ignored/skipped errors.