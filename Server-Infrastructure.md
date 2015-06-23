Currently we have geonode mixed in with other services on kartoza4. I prefer that it is discretely installed into its own server instance. This ticket lays out the deployment plans and requirements for Hendrik (@hvisage) to follow.

# Standard requirements

* Server installation should be scripted and repeatable with Ansible
* Virtual host installations should be scripted and repeatable with Ansible
* We should have backups in place from the outset for all components that are not ephemeral and not stored in revision control
* We should receive system health status notifications for critical events (disk full, server down etc.) and not be spammed with less critical messages causing us to ignore important messages
* Proxmox should be used for partitioning the host into virtual machines
* The procedure for setting up the machine (primarily invoking the ansible scripts) should be documented and added to the InaSAFE wiki at https://github.com/AIFDR/inasafe/wiki
* SSH password authentication should be disabled in favour of key based auth only
* General security best practices should be applied to all servers (and documented via the Ansible script)
* SSH should be run on port 8697 on all hosts.

# Provisioning

* The new server has been provisioned with 32GB RAM and 2 x 3TB enterprise disks
* We need to request additional IP addresses for the VM's unless we can use masquerading with proxmox

# Architecture

The system should be divided into 3 virtual machines:

* Linux server running  Ubuntu 14.04 running docker name: **docker.inasafe.org**
* Linux server running Ubuntu 14.04 name: **geonode.inasafe.org**
* Windows server running Windows 64 bit installed with Jenkins - this is lower priority but we should reserve space for the vm in our planning

## ProxMox platform

Proxmox GUI: http://proxmox1.inasafe.org:8006

## Docker VM

* The docker VM should be installed with a bare bones 14.04 installation
* This VM should be allocated 1TB of disk space
* This VM should be allocated 16 GB of RAM
* Docker should be installed from the upstream docker repos (not the out of date packages provided by ubuntu)
* docker-compose must be installed
* nginx should be installed via apt and the Nginx configurations form kartoza4 should be copied over and deployed
* docker based services should be spun up
* DNS entries currently pointing to kartoza4 should be updated to point to this VM
* Tim to provide input on deployment of the additional Docker containers

### DNS

Record | Notes
----------|----------------
inasafe.org | Main website for InaSAFE running wordpress in docker
staging.inasafe.org | Test website for InaSAFE running wordpress in docker
docs.inasafe.org | Main documentation repository for training materials (master)
staging.docs.inasafe.org | Staging documentation repository for training materials (develop)
changelog.inasafe.org | Production site for compiling changelogs for each release
data.inasafe.org | Download service for sample datasets. Datasets provisioned with btsync. To be replaced with GeoNode.
experimental.inasafe.org | Experimental plugin repository for InaSAFE QGIS plugin
floods.inasafe.org | Production site for flood reporting system written in django, deployed in docker.
staging.floods.inasafe.org | Staging site for flood reporting system written in django, deployed in docker.
osm.inasafe.org | Production download server for OSM data used in InaSAFE, written in flask
users.inasafe.org | Production user map web site. Written in django, deployed in docker.
staging.inasafe.org | Staging user map web site. Written in django, deployed in docker.
realtime.inasafe.org | Production realtime earthquake impact report. This is a **critical** service. Currently static html, will soon be django in docker.

### Ports

Port | Service | Purpose
------|-------------|-------------
8697 | SSH     | Sysadmin access to host using keys only
80 | Web | Public access to the inasafe websites. Traffic on this port should redirect to 443. Nginx will reverse proxy traffic into the host.
443 | TLS/Web | Public access to the inasafe websites. Nginx will reverse proxy traffic into the host.
9222 | SFTP | Used to publish shakemaps in near realtime from BMKG in Indonesia to our server. This is  **critical** service.
???? | btsync | Used to synchronise datasets for realtime. In their docker container, btsync services use 55555 and 8888, but these are not exposed to the host. However this protocol's traffic needs to be allowed in & out of the server.

## Geonode Common
### Mounts
PostgreSQL backup target: /data/dbbackups 
Geoserver data dir: /usr/share/geoserver/data

## Geonode VM (ref #1241)

* The geonode VM should be installed with a bare bones 14.04 installation
* This VM should be allocated 1TB of disk space
* This VM should be allocated 8 GB of RAM
* Geonode should be deployed from packages to this server
* @gubuntu to provide guidance as to the scripting of the installation procedure

### DNS

Record | Notes
----------|----------------
geonode.inasafe.org | Data portal for InaSAFE downloadable data
geoserver.inasafe.org | Map server backend for InaSAFE downloadable data

Comment from Gavin: The geoserver sub-domain is unnecessary since geoserver will be at geonode.inasafe.org/geoserver

### Ports

Port | Service | Purpose
------|-------------|-------------
8697 | SSH     | Sysadmin access to host using keys only
80 | Web | Public access to the geonode website. Traffic on this port should redirect to 443
443 | TLS/Web | Public access to the geonode website.
8080 | Web | Public access to the geoserver website. Needed for Geonode to function. This is reverse-proxied from 8080 internally (i.e. it's not necessary to configure)

## Geonode Testing VM

* The testing geonode VM should be installed with a bare bones 14.04 installation
* This VM should be allocated 500GB of disk space
* This VM should be allocated 4 GB of RAM
* Geonode should be deployed from packages to this server
* @gubuntu to provide guidance as to the scripting of the installation procedure
* DNS entry for staging.geonode.insasafe.org should be pointed to this server

### DNS

Record | Notes
----------|----------------
staging.geonode.inasafe.org | Data portal for InaSAFE downloadable data
staging.geoserver.inasafe.org | Map server backend for InaSAFE downloadable data

Comment from Gavin: The geoserver sub-domain is unnecessary since geoserver will be at staging.geonode.inasafe.org/geoserver

### Ports

Port | Service | Purpose
------|-------------|-------------
8697 | SSH     | Sysadmin access to host using keys only
80 | Web | Public access to the geonode test website. Traffic on this port should redirect to 443
443 | TLS/Web | Public access to the test geonode website.
8080 | Web | Public access to the geoserver website. Needed for Geonode to function. This is reverse-proxied from 8080 internally (i.e. it's not necessary to configure)

## Windows VM

* The VM should be allocated 4GB of RAM
* This VM should be allocated 500GB of disk space
* The VM should be installed with a bare bones Windows 8 installation
* We will install Jenkins in the windows VM and set it autorun tests
* This VM is lowest priority

### DNS

Record | Notes
----------|----------------
windows.jenkins.inasafe.org | Windows jenkins server for InaSAFE

### Ports
Port | Service | Purpose
------|-------------|-------------
????  | RDP     | Sysadmin access to host over secure tunnel or VPN. @hvisage to advise on options
443 | TLS/Web | Public access to the Jenkins website. Still to be determined if we need this but I think we will.

# Public ssh keys

* All VM's set up should include Tim's ssh public keys and an account with username 'timlinux' set up for me. Tim will send ssh key separately. 
* And user 'gavin' on both geonode VMs.
* And these users on docker and geonode VMs:
** Richard
** Ismail 
** Rizky
** Christian
** Jannes 
** Etienne
** Maria

## Firewall

firewall GUI: http://vfw1.inasafe.org:4433 (https://5.9.166.170:4433/ until DNS is configured)

### IP addresses and NAT config

VM | LAN | Access port | WAN
------|-------------|------------|---------------
docker | 10.10.10.10 | | 5.9.160.107
geonode | 10.10.10.11 |  | 5.9.160.105
staging.geonode | 10.10.10.12 |  | 5.9.160.106
windows.jenkins | 10.10.10.13 | | 5.9.160.108
vfw1 | -- | https://:4433/ | 5.9.166.170
proxmox1 | -- | https://:8006 | 5.9.108.141

# Network Diagram

https://www.lucidchart.com/invitations/accept/a3e17101-934b-4ec3-88dd-a50c3f524ef6

![inasafe network diagram - new page](https://cloud.githubusercontent.com/assets/178003/8062093/224b4442-0ef8-11e5-9465-fe4eb378c5c7.png)

# CC

@hvisage
@gubuntu 