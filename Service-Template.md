**This is a configuration description template. Copy and paste the contents below into a new page and then fill out the details in each section as needed. The page you create should be named in the format: ``service-<url>`` e.g. ``service-inasafe.org``. Be sure to add an entry to the service list page too at [Service Directory](Services-Directory).**

# Overview

Please see [Service Directory](Services-Directory) for an overview of all running services.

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