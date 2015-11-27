This page provides an index to all the running services used for InaSAFE. Click through to the service specific page to find detailed information on how to deploy that service on a fresh service, how to get backups etc. When adding a service here, please ensure to create a service description page adhering to the [Service Description Template](Service Template).

## Production services

If the server goes down you can run these commands:

```
#!/bin/bash
# Start the main inasafe website
cd /home/data/inasafe.org
make web
# Start the changelog service
cd /home/data/changelog.inasafe.org/deployment
make web
# Start the data server with btsync
cd /home/data/data.inasafe.org
docker-compose up -d
# Start the OSM download service
cd /home/data/osm-reporter
docker-compose up -d
# Start the realtime website
cd /home/data/inasafe-django/deployment
make web
# Start the realtime processing service for EQ
cd /home/data/docker-realtime-orchestration
make web
# Start the nightly build service
cd /home/data/nightly.inasafe.org
docker-compose up -d
# Start the data.inasafe.org service
cd /home/data/data.inasafe.org
docker-compose up -d
```

These services should come up automatically on server reload:

```
realtime_inasafe_run_3
projecta-uwsgi
nightlyinasafeorg_cron_1
projecta-db-backups
projecta-smtp
projecta-db
realtime_sftp
realtime_sftp_1
datainasafeorg_btsync_1
datainasafeorg_sftpbackup_1
```




### Service details

Service   | Details | IP                  | Notes
-------- | --------|------------------- | --------------------------------------
http://inasafe.org | [view details](Service-inasafe.org) | 5.9.160.107 |Main website for InaSAFE running wordpress in docker
http://docs.inasafe.org | [view details](Service-docs.inasafe.org) | 5.9.160.107 | Main documentation repository for training materials (master)
http://changelog.inasafe.org | [view details](Service-changelog.inasafe.org) | 5.9.160.107 | Production site for compiling changelogs for each release
http://data.inasafe.org | [view details](Service-data.inasafe.org) | 5.9.160.107 | Download service for sample datasets. Datasets provisioned with btsync. To be replaced with GeoNode.
http://floods.inasafe.org | [view details](Service-floods.inasafe.org) | 5.9.160.107 | Production site for flood reporting system written in django, deployed in docker.
http://osm.inasafe.org | [view details](Service-osm.inasafe.org) | 5.9.160.107 | Production download server for OSM data used in InaSAFE, written in flask
http://users.inasafe.org | [view details](Service-users.inasafe.org) | 5.9.160.107 | Production user map web site. Written in django, deployed in docker.
http://realtime.inasafe.org | [view details](Service-realtime.inasafe.org) | 5.9.160.107 | Production realtime earthquake impact report. This is a **critical** service. Currently static html, will soon be django in docker.
http://experimental.inasafe.org | [view details](Service-experimental.inasafe.org) | 5.9.160.107 | Experimental plugin repository for InaSAFE QGIS plugin - ad hoc builds
http://nightly.inasafe.org | [view details](Service-nightly.inasafe.org) | 5.9.160.107 | Experimental plugin repository for InaSAFE QGIS plugin - nightly builds
http://geonode.inasafe.org | [view details](Service-geonode.inasafe.org) | 5.9.160.105 | Data repository for InaSAFE
http://api.inasafe.org | [view details](Service-api.inasafe.org) | 5.9.160.107 | API Documentation for InaSAFE


### Quick restart guide

## Staging services

Service   | Details | IP                  | Notes
-------- | --------|------------------- | --------------------------------------
http://staging.inasafe.org | [view details](Service-staging.inasafe.org) | TBD |Staging website for InaSAFE running wordpress in docker
http://staging.docs.inasafe.org | [view details](Service-staging.docs.inasafe.org) | 213.133.111.115 | Staging  documentation repository for training materials (develop)
http://staging.floods.inasafe.org | [view details](Service-staging.floods.inasafe.org) | TBD | Production site for flood reporting system written in django, deployed in docker.
http://staging.osm.inasafe.org | [view details](Service-staging.osm.inasafe.org) | TBD | Staging download server for OSM data used in InaSAFE, written in flask
http://staging.users.inasafe.org | [view details](Service-staging.users.inasafe.org) | TBD | Staging user map web site. Written in django, deployed in docker.
http://staging.realtime.inasafe.org | [view details](Service-staging.realtime.inasafe.org) | TBD | Staging realtime earthquake impact report. Django in docker.
http://staging.geonode.inasafe.org | [view details](Service-staging.geonode.inasafe.org) | TBD | Staging data repository for InaSAFE.
http://staging.data.inasafe.org | [view details](Service-staging.data.inasafe.org) | 213.133.111.115 | Staging training data repository for InaSAFE.