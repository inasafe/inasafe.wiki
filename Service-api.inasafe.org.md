**This is a configuration description template. Copy and paste the contents below into a new page and then fill out the details in each section as needed. The page you create should be named in the format: ``service-<url>`` e.g. ``service-inasafe.org``. Be sure to add an entry to the service list page too at [Service Directory](Service-Directory).**

# Overview

Please see [Service Directory](Service-Directory) for an overview of all running services.

This page describes how to setup and deploy a fresh instance of the docs.inasafe.org service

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

## Generating API docs
We generated manually InaSAFE API doc from the source code. You need to do these steps below on Ubuntu with sphinx installed.
1. Checkout `inasafe` and `inasafe-doc` in the same directory
2. Go to `inasafe`'s root directory
3. run `make apidocs`
4. Your API will be ready in under `docs/_build` directory


Add a list of bash commands here used to successfully setup and configure the service.

```
# going to serve from /home/data
mkdir /home/data
cd /home/data

# Upload the generated API docs to the server under /home/data
# create an nginx config
sudo cd /etc/nginx/sites-available
touch api.inasafe.org.nginx.conf
# add the following into it:
---
server {
    listen 80;

    server_name api.inasafe.org;
    root /home/data/api.inasafe.org/docs/output/html;
    index index.html index.htm;

    location / {
        # as directory, then fall back to displaying a 404.
        try_files $uri $uri/ =404;
    }
}
---

cd ../sites-enabled
sudo ln -s ../sites-available/docs.inasafe.org.nginx.conf

# and check if all is ok:
sudo nginx -t
```

If the final command above shows the nginx configuration is without errors then do:

```
sudo /etc/init.d/nginx reload
```

# DNS

This service is running on 5.9.160.107 (see the service list), AND served via Cloudflare: https://www.cloudflare.com/a/login and https://www.cloudflare.com/a/dns/inasafe.org

# Validation

When running correctly the service will show the build time in the footer. Note that this is the server time, so check the time on the server with command

```
date
```

and check if the string  "last build" shows around that date. 

Be sure about the Cloudflare status, if all is cached it's possible you are looking at the cached version.


# Backups

This is a static site, build from github: there are no backup scripts.


# Restoring from backups

This is a static site, so nothing to restore. Just install AND build the service again from Github