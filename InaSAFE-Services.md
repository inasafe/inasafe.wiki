This page provides an index to all the running services used for InaSAFE. Click through to the service specific page to find detailed information on how to deploy that service on a fresh service, how to get backups etc. When adding a service here, please ensure to create a service description page adhering to the [Service Description Template](Service Description Template).

Record   | Details | IP                  | Notes
-------- | --------|------------------- | --------------------------------------
inasafe.org | [view details](inasafe.org-configuration) | 5.9.160.107 |Main website for InaSAFE running wordpress in docker
docs.inasafe.org | [view details](docs.inasafe.org-configuration) | 5.9.160.107 | Main documentation repository for training materials (master)
changelog.inasafe.org | [view details](changelog.inasafe.org-configuration) | 5.9.160.107 | Production site for compiling changelogs for each release
data.inasafe.org | [view details](data.inasafe.org-configuration) | 5.9.160.107 | Download service for sample datasets. Datasets provisioned with btsync. To be replaced with GeoNode.
floods.inasafe.org | [view details](floods.inasafe.org-configuration) | 5.9.160.107 | Production site for flood reporting system written in django, deployed in docker.
osm.inasafe.org | [view details](osm.inasafe.org-configuration) | 5.9.160.107 | Production download server for OSM data used in InaSAFE, written in flask
users.inasafe.org | [view details](users.inasafe.org-configuration) | 5.9.160.107 | Production user map web site. Written in django, deployed in docker.
realtime.inasafe.org | [view details](realtime.inasafe.org-configuration) | 5.9.160.107 | Production realtime earthquake impact report. This is a **critical** service. Currently static html, will soon be django in docker.
experimental.inasafe.org | [view details](experimental.inasafe.org-configuration) | 5.9.160.107 | Experimental plugin repository for InaSAFE QGIS plugin - ad hoc builds
nightly.inasafe.org | [view details](nightly.inasafe.org-configuration) | 5.9.160.107 | Experimental plugin repository for InaSAFE QGIS plugin - nightly builds
geonode.inasafe.org | [view details](geonode.inasafe.org-configuration) | 5.9.160.105 | Data repository for InaSAFE