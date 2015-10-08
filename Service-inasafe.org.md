# Overview

Please see [Service Directory](Service-Directory) for an overview of all running services.

This page describes how to setup and deploy a fresh instance of the http://inasafe.org home page.

# Pre-requisites

We assume the following:

* user doing configuration has sudo rights
* user doing configuration is in the docker group
* ``git`` is installed on the host
* ``nginx`` is installed on the host
* ``docker`` is installed on the host 
* ``docker-compose`` is installed on the host 
* ``links2`` is installed on the host

```sudo apt-get install git nginx link2```

Use docker and docker-compose from the upstream docker repos please.

# Setup procedure

**Note:** Only follow this procedure for initial setup - it is destructive!

```
sudo mkdir /home/data
sudo chgrp docker /home/data
cd /data
git clone git://github.com/AIFDR/inasafe.org.git
cd inasafe.org
cp <path to most recent sql backup> backups/wordpress.sql
sudo rm -rf wp-content/*
sudo tar xfz <path to most recent wp-content backup>
sudo chown -R www-data.www-data wp-content/
make webwithrestore
```

You should see the docker ps listing at the end of this process showing the two InaSAFE.org containers e.g.:

```
CONTAINER ID        IMAGE                       COMMAND                CREATED             STATUS                  PORTS                           NAMES
8442bb6df913        tutum/wordpress-stackable   "/run.sh"              1 seconds ago       Up Less than a second   0.0.0.0:8101->80/tcp            inasafeorg_wordpress_1      
32b689b79864        tutum/mysql:5.5             "/run.sh"              2 seconds ago       Up 1 seconds            3306/tcp                        inasafeorg_db_1   
```

------------------

**Note:** You normally won't need to do this!

If the site is being restored from the staging server (e.g. you were testing new features in staging and want to migrate them to production then you also need to do:

```sql
docker exec -ti inasafeorg_db_1 mysql wordpress -Bse "UPDATE wp_options SET option_value = replace(option_value, 'http://blogtest.inasafe.org', 'http://inasafe.org') WHERE option_name = 'home' OR option_name = 'siteurl';"
docker exec -ti inasafeorg_db_1 mysql wordpress -Bse "UPDATE wp_posts SET guid = replace(guid, 'http://blogtest.inasafe.org','http://inasafe.org');"
docker exec -ti inasafeorg_db_1 mysql wordpress -Bse "UPDATE wp_posts SET post_content = replace(post_content, 'http://blogtest.inasafe.org', 'http://inasafe.org');"
docker exec -ti inasafeorg_db_1 mysql wordpress -Bse "UPDATE wp_postmeta SET meta_value = replace(meta_value,'http://www.oldurl','http://www.newurl');"

```
------------------

Once they are running, create the nginx symlink:

```
cd /etc/nginx/sites-enabled
sudo ln -s /home/data/inasafe.org/inasafe.org.nginx.conf .
sudo nginx -t
```

If the final command above shows the nginx configuration is without errors then do:

```
sudo /etc/init.d/nginx reload
```

# DNS

Add / alter your DNS so that the ``@`` / ``inasafe.org`` record points to:

```
5.9.160.107
```

# Validation

Test locally on the host with elinks2:

```
links2 http://localhost:8101
```


When running correctly the service will be available by visiting http://inasafe.org


# Backups

To create nightly backups, add the following line to the crontab:

```
0 22 * * * cd /home/data/inasafe.org && make dbbackup && make wpbackup
```

Backups will be placed in the ``backups`` directory using the scheme:

```
<backup folder>/<year>/<month>/<day><month><year>.sql
<backup folder>/<year>/<month>/<day><month><year>.wp-content-backup.tar.gz
```

# Restoring from backups

Retrieve a copy of the most recent backups. 

## Database restore

Move the latest sql backup into the backups directory as ``wordpress.sql`` and then run ``make dbrestore``. e.g

```
cp backups/2015/09/07September2015.sql backups/wordpress.sql
```

## WP Content restore

Note you should avoid restoring any backup pre 7 September 2015 since it will contain staging urls only.

Extract the latest wp-content folder, replacing the wp-content folder. e.g.

```
cd /data/inasafe.org
sudo tar xfz /home/data/inasafe.org/backups/2015/09/07September2015.wp-content-backup.tar.gz
```
